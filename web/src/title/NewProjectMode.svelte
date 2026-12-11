<script lang="ts">
  import { OsmLoader } from "abstreet-svelte-utils/osm";
  import { SplitComponent } from "abstreet-svelte-utils/top_bar_layout";
  import type { Feature, Polygon } from "geojson";
  import { PolygonToolLayer } from "maplibre-draw-polygon";
  import { onMount } from "svelte";
  import { Loading, ModeLink, pageTitle, safeFetch } from "../common";
  import {
    appFocus,
    assetUrl,
    backend,
    currentProjectID,
    map,
    mode,
    projectStorage,
  } from "../stores";
  import { Backend } from "../wasm";
  import {
    afterProjectLoaded,
    loadingMessage,
    loadingProgress,
    loadProject,
  } from "./loader";

  let newProjectName = $state("");
  let example: string | null = $state(null);
  let exampleAreas: [string, [string, string][]][] = $state([]);
  let loading = $state("");

  onMount(async () => {
    let resp = await safeFetch(assetUrl("severance_pbfs/areas.json"));
    exampleAreas = await resp.json();
  });

  async function onload(
    osmInput: Uint8Array,
    boundary: Feature<Polygon> | null,
  ) {
    if (!boundary) {
      // The backend needs a study area boundary, and re-fetches OSM data from
      // Overpass using it when a project is reopened
      window.alert(
        "Loading from a file isn't supported yet; import from Overpass instead",
      );
      return;
    }
    loading = "Loading OSM";
    try {
      let studyAreaName = undefined;
      $backend = new Backend(
        undefined,
        osmInput,
        boundary,
        $appFocus,
        studyAreaName,
        newProjectName,
        $projectStorage.dbSchemaVersion,
      );

      const projectID = $projectStorage.createProject($backend.toSavefile());
      // Calling loadProject would immediately re-fetch OSM data from Overpass
      // and recreate the backend. Instead, just call some of the things
      // it does.
      $currentProjectID = projectID;
      afterProjectLoaded(projectID);
      $mode = { mode: "add-neighbourhood" };
    } catch (err) {
      window.alert(`Couldn't import from Overpass: ${err}`);
    }
    loading = "";
  }

  function onerror(msg: string) {
    loading = "";
    window.alert(msg);
  }

  export async function loadExample() {
    if (!example) {
      return;
    }

    let projectID;
    try {
      projectID = $projectStorage.createEmptyProject(newProjectName, example);
    } catch (err) {
      example = null;
      window.alert(`Couldn't create project: ${err}`);
      return;
    }
    await loadProject(projectID);
    $mode = { mode: "add-neighbourhood" };
  }
</script>

<Loading {loading} progress={100} />
<Loading loading={$loadingMessage} progress={$loadingProgress} />

<SplitComponent>
  {#snippet top()}
    <nav aria-label="breadcrumb">
      <ul>
        <li>
          <ModeLink mode={{ mode: "title" }} />
        </li>
        <li>{pageTitle($mode.mode)}</li>
      </ul>
    </nav>
  {/snippet}

  {#snippet left()}
    <div>
      <label>
        Project name:
        <input type="text" bind:value={newProjectName} />
      </label>
    </div>

    {#if newProjectName}
      <label>
        Load a built-in area:
        <select bind:value={example} onchange={() => loadExample()}>
          <option value=""></option>
          {#each exampleAreas as [country, areas]}
            <optgroup label={country}>
              {#each areas as [value, label]}
                <option {value}>{label}</option>
              {/each}
            </optgroup>
          {/each}
        </select>
      </label>

      <i>or...</i>

      <div>
        <OsmLoader
          map={$map}
          {onload}
          onloading={(msg) => (loading = msg)}
          {onerror}
        />
      </div>
    {/if}
  {/snippet}

  {#snippet main()}
    <PolygonToolLayer />
  {/snippet}
</SplitComponent>
