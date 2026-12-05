<script>
  import defaults from "../defaults";

  import LastFmIcon from "../icons/LastFmIcon.svelte";
  import Button from "../shared/Button.svelte";
  import Loader from "../shared/Loader.svelte";
  import {
    currentChartList,
    currentChartId,
    currentChartStyle,
    settings,
    settingsVisible,
  } from "../store";
  import isValidURL from "../utils/isValidURL";
  import Column from "./Column.svelte";

  if (
    !$currentChartList.find((chart) => chart.id === $currentChartId)
      .lastfmCollageOptions
  ) {
    $currentChartList[
      $currentChartList.findIndex((chart) => chart.id === $currentChartId)
    ].lastfmCollageOptions = defaults.lastfmCollageOptions;
  }

  let chartHasItems = false;

  $: {
    let current_chart = $currentChartList.find(
      (chart) => chart.id === $currentChartId
    );
    let collageList, rows, columns;
    switch ($currentChartStyle) {
      case "lastfm_collage":
        collageList = current_chart.lastfmCollageList;
        rows = current_chart.lastfmCollageOptions.rows;
        columns = current_chart.lastfmCollageOptions.columns;
        break;
      default:
        collageList = current_chart.albumCollageList;
        rows = current_chart.albumCollageOptions.rows;
        columns = current_chart.albumCollageOptions.columns;
        break;
    }
    let temp_list = collageList;
    for (let row_index = 0; row_index < rows; row_index++) {
      if (!collageList[row_index]) {
        let row = [];
        for (let column_index = 0; column_index < columns; column_index++) {
          let column = undefined;
          row.push(column);
        }
        temp_list.push(row);
      } else {
        for (let column_index = 0; column_index < columns; column_index++) {
          if (!temp_list[row_index][column_index]) {
            temp_list[row_index][column_index] = undefined;
          }
        }
      }
    }
    if (collageList[0][0]) {
      chartHasItems = true;
    } else {
      chartHasItems = false;
    }
    switch ($currentChartStyle) {
      case "lastfm_collage":
        current_chart.lastfmCollageList = temp_list;
        break;
      default:
        current_chart.albumCollageList = temp_list;
        break;
    }
    localStorage.setItem("currentChartList", JSON.stringify($currentChartList));
  }

  let currentList;
  let albumCollageOptions;

  switch ($currentChartStyle) {
    case "lastfm_collage":
      currentList = $currentChartList.find(
        (chart) => chart.id === $currentChartId
      ).lastfmCollageList;
      albumCollageOptions = $currentChartList.find(
        (chart) => chart.id === $currentChartId
      ).lastfmCollageOptions;
      break;
    default:
      currentList = $currentChartList.find(
        (chart) => chart.id === $currentChartId
      ).albumCollageList;
      albumCollageOptions = $currentChartList.find(
        (chart) => chart.id === $currentChartId
      ).albumCollageOptions;
      break;
  }

  $: {
    switch ($currentChartStyle) {
      case "lastfm_collage":
        currentList = $currentChartList.find(
          (chart) => chart.id === $currentChartId
        ).lastfmCollageList;
        albumCollageOptions = $currentChartList.find(
          (chart) => chart.id === $currentChartId
        ).lastfmCollageOptions;
        break;
      default:
        currentList = $currentChartList.find(
          (chart) => chart.id === $currentChartId
        ).albumCollageList;
        albumCollageOptions = $currentChartList.find(
          (chart) => chart.id === $currentChartId
        ).albumCollageOptions;
        break;
    }
  }

  let askForReAuth = false;
  let reAuthReason = null;
  let showLoader = false;
  let lastFmItems;

  const getResults = (time_range, username) => {
    if (username && username.length > 0) {
      showLoader = true;
      fetch(
        `https://ws.audioscrobbler.com/2.0/?method=user.gettopalbums&limit=50&period=${time_range}&user=${
          username ? username : ""
        }&api_key=LASTFM_KEY&format=json`
      )
        .then((res) => res.json())
        .then((results) => {
          if (results.error) {
            askForReAuth = true;
            reAuthReason = results.message + ".";
            showLoader = false;
          } else if (results[`topalbums`]) {
            let items = results[`topalbums`][`album`];
            lastFmItems = items.map((item) => {
              let img_url = item.image[3]["#text"];
              return {
                artist: item.artist.name,
                album: item.name,
                title: `${item.artist.name} - ${item.name}`,
                id: `col-${Math.random() * 10 + Math.random()}-${
                  item.artist.name
                }-${item.name}`,
                img_url,
              };
            });
            showLoader = false;
          }
        })
        .catch((err) => {
          console.error(err);
          showLoader = false;
        });
    }
  };

  let time_range = $currentChartList.find(
    (chart) => chart.id === $currentChartId
  ).lastfmCollageOptions.time_range;

  $: {
    time_range = $currentChartList.find((chart) => chart.id === $currentChartId)
      .lastfmCollageOptions.time_range;
  }

  $: {
    if ($currentChartStyle === "lastfm_collage") {
      let lastFmUsername = $settings.lastFmUsername;
      if (!lastFmUsername || lastFmUsername.length === 0) {
        askForReAuth = true;
        reAuthReason = "Last.fm Username Not Added To Settings.";
      }
      if (lastFmUsername && lastFmUsername.length !== 0 && !chartHasItems) {
        getResults(time_range, $settings.lastFmUsername);
        /* 
          // For tests only
          lastFmItems = Array(25)
          .fill({
            artist: "Eno",
            album: "Green World",
            title: `Eno - Green World`,
            img_url: "favicon.png",
          })
          .map((item) => {
            return {
              ...item,
              id:
                "col" +
                Math.random() * 10 +
                20 * Math.random() +
                "eno-green-world",
            };
          }); */
      }
    }
  }

  $: {
    if (
      $currentChartStyle === "lastfm_collage" &&
      lastFmItems &&
      lastFmItems.length > 0
    ) {
      let current_chart = $currentChartList.find(
        (chart) => chart.id === $currentChartId
      );
      let lastFmCollageList = [];
      let current_column = 0;
      for (
        let row_index = 0;
        row_index < current_chart.lastfmCollageOptions.rows;
        row_index++
      ) {
        let row = [];
        for (
          let column_index = 0;
          column_index < current_chart.lastfmCollageOptions.columns;
          column_index++
        ) {
          let column = null;
          column = lastFmItems[current_column];
          row.push(column);
          current_column += 1;
        }
        lastFmCollageList.push(row);
      }
      current_chart.lastfmCollageList = lastFmCollageList;
      $currentChartList[
        $currentChartList.findIndex((chart) => chart.id === $currentChartId)
      ] = current_chart;
    }
  }

  $: {
    localStorage.setItem("currentChartList", JSON.stringify($currentChartList));
  }
</script>

<style lang="scss">
  .album-collage,
  .lastfm-collage {
    display: inline-flex;
    width: max-content;
    position: relative;
  }
  #name-container {
    background: #000;
    padding-left: 0 !important;
    display: block;

    .name-row {
      margin-bottom: 1.5rem;
    }
  }
  #collage-container {
    background: #000;
    display: inline-block;
    padding: 7px;
    box-sizing: border-box;

    .row {
      display: flex;
      width: 100%;
      margin-bottom: 5px;

      &:last-child {
        margin-bottom: 0 !important;
      }
    }
  }

  :root {
    --item-scale: 12vw;
    --item-size: calc(var(--item-scale) * var(--item-zoom));
  }

  .inline-name-row {
    display: flex;
    width: 100%;
  }

  .inline-name-row:last-child {
    margin-bottom: 0 !important;
  }

  .inline-name-row .name {
    min-width: var(--item-size);
    max-width: var(--item-size);
    text-align: center;
    white-space: normal;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
    overflow: hidden;
    text-overflow: ellipsis;

    &:last-child {
      margin-right: 0 !important;
    }
  }

  :global(.column img) {
    width: inherit !important;
    height: 100% !important;
    border-radius: 0 !important;
  }

  .overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    background: #303030e3;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  .reason {
    margin-bottom: 0.75rem;
  }

  @media screen and (max-width: 1024px) {
    .album-collage,
    .lastfm-collage {
      max-width: none;
      box-sizing: border-box;
    }
  }
</style>

<div
  id={$currentChartStyle === 'lastfm_collage' ? 'lastfm-collage' : 'album-collage'}
  class={$currentChartStyle === 'lastfm_collage' ? 'lastfm-collage' : 'album-collage'}
  style="background: {isValidURL(albumCollageOptions.background) ? `url(${albumCollageOptions.background})` : albumCollageOptions.background}; font-family: {albumCollageOptions.font};">
  {#if $currentChartStyle === 'lastfm_collage'}
    <div
      class:overlay={(chartHasItems ? false : askForReAuth ? true : false) || showLoader}>
      {#if chartHasItems ? false : askForReAuth && reAuthReason ? true : false}
        <div class="reason">Error: {reAuthReason}</div>
        <Button
          label="Add LastFm Username"
          onClick={() => settingsVisible.set(true)}>
          <LastFmIcon />
        </Button>
      {/if}
      {#if showLoader}
        <Loader />
      {/if}
    </div>
  {/if}
  <div
    id="collage-container"
    style="background: transparent; padding: {albumCollageOptions.padding}px">
    {#each { length: albumCollageOptions.rows } as _, row_index}
      <div
        class="row"
        style="margin-bottom: {albumCollageOptions.gap}px;"
        class:addExtraMargin={albumCollageOptions.titlesBelowCover}>
        {#each { length: albumCollageOptions.columns } as _, column_index}
          <Column
            {row_index}
            {column_index}
            current_list={currentList}
            gap={albumCollageOptions.gap} />
        {/each}
      </div>
      {#if albumCollageOptions.showAlbumTitles && albumCollageOptions.titlesBelowCover}
        <div
          class="inline-name-row"
          style="margin-bottom: {albumCollageOptions.gap}px; color: {albumCollageOptions.fontColor}">
          {#each { length: albumCollageOptions.columns } as _, column_index}
            <div
              class="name"
              style="margin-right: {albumCollageOptions.gap}px;">
              {#if currentList[row_index][column_index]}
                {currentList[row_index][column_index].title}
              {/if}
            </div>
          {/each}
        </div>
      {/if}
    {/each}
  </div>
  {#if albumCollageOptions.showAlbumTitles && !albumCollageOptions.titlesBelowCover}
    <div
      id="name-container"
      style="background: transparent; color: {albumCollageOptions.fontColor};  padding: {albumCollageOptions.padding}px;">
      {#each { length: albumCollageOptions.rows } as _, row_index}
        <div class="name-row">
          {#each { length: albumCollageOptions.columns } as _, column_index}
            <div
              class="name">
              {#if currentList[row_index] && currentList[row_index][column_index]}
                {currentList[row_index][column_index].title}
              {/if}
            </div>
          {/each}
        </div>
      {/each}
    </div>
  {/if}
</div>
