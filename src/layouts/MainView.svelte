<script>
  import Header from "../MainView/Header.svelte";
  import Content from "../MainView/Content.svelte";
  import LeftSidebar from "../MainView/LeftSidebar.svelte";
  import RightSidebar from "../MainView/RightSidebar.svelte";
  import {
    currentChartStyle,
    settings,
    searchProvider,
    screenWidth,
    currentChartList,
    currentChartId,
  } from "../store";
  import domtoimage from "dom-to-image-more";
  import { onMount } from "svelte";
  import { saveAs } from "file-saver";
  import defaults from "../defaults";
  import BackupRestoreModal from "../MainView/BackupRestoreModal.svelte";
  import dataURItoBlob from "../utils/dataURItoBlob";

  if (window.location.toString().includes("authorizeSpotify")) {
    if (window.location.hash.length > 0) {
      let access_token = window.location.hash
        .substring(1)
        .split("&")
        .map((key) => key.split("="))[0][1];

      let _settings = [];

      if (localStorage.getItem("settings")) {
        _settings = JSON.parse(localStorage.getItem("settings"));
      }

      if (_settings.length === 0) {
        _settings = $settings;
      }

      $settings = {
        ..._settings,
        spotifyToken: access_token,
      };

      localStorage.setItem("settings", JSON.stringify($settings));
    }
  }

  const loadSettings = () => {
    if (localStorage && localStorage.getItem("settings")) {
      let _settings = JSON.parse(localStorage.getItem("settings"));
      Object.keys($settings).forEach((key) => {
        if (!_settings[key]) {
          _settings[key] = $settings[key];
        }
      });
      $settings = _settings;
    } else {
      localStorage.setItem("settings", JSON.stringify($settings));
    }

    if (localStorage && localStorage.getItem("searchProvider")) {
      $searchProvider = localStorage
        .getItem("searchProvider")
        .toString()
        .replaceAll(/\W/g, "");
    } else {
      if ($searchProvider) {
        localStorage.setItem("searchProvider", $searchProvider.toString());
      }
    }

    if (localStorage && localStorage.getItem("currentChartStyle")) {
      $currentChartStyle = localStorage.getItem("currentChartStyle");
    } else {
      if ($currentChartStyle) {
        localStorage.setItem(
          "currentChartStyle",
          $currentChartStyle.toString()
        );
      }
    }

    if (localStorage && localStorage.getItem("currentChartList")) {
      let chartList = JSON.parse(localStorage.getItem("currentChartList"));
      chartList.forEach((chart, index) => {
        // Custom Album Collage Options
        let albumCollageOptions = chart.albumCollageOptions;
        Object.keys(defaults.albumCollageOptions).forEach((option) => {
          if (!albumCollageOptions[option]) {
            const currentOption = $currentChartList[index].albumCollageOptions[option];
            if (typeof currentOption !== 'undefined' && currentOption !== null) {
              albumCollageOptions[option] = currentOption;
            } else {
              albumCollageOptions[option] =
                defaults.albumCollageOptions[option];
            }
          }
        });
        $currentChartList[index].albumCollageOptions = albumCollageOptions;

        // Last.fm Collage Options
        let lastfmCollageOptions = chart.lastfmCollageOptions || undefined;
        if (!lastfmCollageOptions) {
          lastfmCollageOptions = defaults.lastfmCollageOptions;
        }
        Object.keys(defaults.lastfmCollageOptions).forEach((option) => {
          if (
            !lastfmCollageOptions[option] &&
            $currentChartList[index].lastfmCollageOptions
          ) {
            const currentOption = $currentChartList[index].lastfmCollageOptions[option];
            if (typeof currentOption !== 'undefined' && currentOption !== null) {
              lastfmCollageOptions[option] = currentOption;
            } else {
              lastfmCollageOptions[option] =
                defaults.lastfmCollageOptions[option];
            }
          }
        });
        $currentChartList[index].lastfmCollageOptions = lastfmCollageOptions;

        if (!chart.lastfmCollageList) {
          $currentChartList[index].lastfmCollageList = [];
        }
      });
    } else {
      localStorage.setItem("currentChartList", JSON.stringify($currentChartList));
    }
  };

  onMount(() => {
    $screenWidth = document.documentElement.clientWidth;
    loadSettings();
  });

  const downloadChart = () => {
    let use_cloned = false;
    let cloned_el = undefined;

    if (
      $currentChartStyle.includes("collage") &&
      document.documentElement.clientWidth > 600
    ) {
      console.log("start collage clone");
      cloned_el = document
        .getElementById(`${$currentChartStyle.replaceAll("_", "-")}`)
        .cloneNode(true);
      cloned_el.id = "cloned-" + cloned_el;
      cloned_el.style.setProperty("--item-size", `25vw`);
      cloned_el.style.setProperty("position", `absolute`);
      cloned_el.style.setProperty("top", `0`);
      cloned_el.style.setProperty("left", `0`);
      cloned_el.style.setProperty("z-index", `-1000`);
      cloned_el.style.setProperty("font-size", `2vw`);
      cloned_el.style.setProperty("background-size", `cover`);
      cloned_el.style.setProperty(
        "background",
        cloned_el.style.getPropertyValue("background") +
          " no-repeat scroll 0% 0%"
      );
      cloned_el.querySelectorAll(`[style*="padding"]`).forEach((padded) => {
        padded.style.setProperty(
          "padding",
          parseInt(padded.style.getPropertyValue("padding").replace("px", "")) *
            2 +
            "px"
        );
      });
      cloned_el
        .querySelectorAll(`[style*="margin-right"]`)
        .forEach((padded) => {
          padded.style.setProperty(
            "margin-right",
            parseInt(
              padded.style.getPropertyValue("margin-right").replace("px", "")
            ) *
              2 +
              "px"
          );
        });
      cloned_el
        .querySelectorAll(`[style*="margin-bottom"]`)
        .forEach((padded) => {
          padded.style.setProperty(
            "margin-bottom",
            parseInt(
              padded.style.getPropertyValue("margin-bottom").replace("px", "")
            ) *
              2 +
              "px"
          );
        });
      document.body.appendChild(cloned_el);
      use_cloned = true;
    }

    let node =
      use_cloned && cloned_el
        ? cloned_el
        : document.getElementById(`${$currentChartStyle.replaceAll("_", "-")}`);
    console.log("start render", node);
    domtoimage
      .toPng(node)
      .then((res) => {
        let blob = dataURItoBlob(res);
        console.log("using saveAs");
        saveAs(
          blob,
          `${
            $currentChartList.find((chart) => chart.id === $currentChartId).name
          }.png`
        );
        if (cloned_el) cloned_el.remove();
      })
      .catch((err) => console.error(err));
  };

</script>

<style lang="scss">
  .main-view {
    background: #3f4246;
    color: #fff;

    width: 100%;
    height: 100%;
    box-sizing: border-box;

    display: grid;
    grid-template-columns: 0.85fr 2fr 0.85fr;
    grid-template-rows: auto auto minmax(0, 1fr);
  }

  .migration-banner {
    grid-column: 1 / -1;
    grid-row: 1;
    background: #f9d77e;
    color: #151c24;
    padding: 0.75rem 1rem;
    text-align: center;
    line-height: 1.5;
    overflow-wrap: anywhere;
  }

  .migration-banner a {
    color: inherit;
    font-weight: 700;
    text-decoration: underline;
  }

  .main-content {
    display: grid;
    grid-template-columns: 0.85fr 2fr 0.85fr;
    grid-column: 1 / 4;
    grid-row: 3 / 4;
    overflow: hidden;
  }

  @media screen and (max-width: 539px) {
    .main-view {
      display: flex;
      flex-direction: column;
    }

    .main-content {
      display: flex;
      flex-direction: column;
      height: 100%;
    }
  }

  @media screen and (min-width: 540px) and (max-width: 1024px) {
    .main-view {
      grid-template-columns: 1fr 1fr;
      grid-template-rows: auto auto minmax(0, 1fr);
    }
  }
</style>

<svelte:window
  on:resize={() => {
    let width = document.documentElement.clientWidth;
    if (width < 539) {
      $screenWidth = width;
    } else if (width < 1280) {
      $screenWidth = width;
    }
  }} />

<div class="main-view">
  <div class="migration-banner" role="note">
    Chartr is now read-only. Please move to
    <a href="https://topchart.amanharwara.com">topchart.amanharwara.com</a>
    to create and edit charts. You can still switch charts, download images, and back up your charts here.
  </div>
  <Header on:download-chart={downloadChart} />
  <div class="main-content">
    <Content />
    <LeftSidebar />
    <RightSidebar />
  </div>
  <BackupRestoreModal />
</div>
