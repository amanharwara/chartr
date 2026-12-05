<script>
  import {
    screenWidth,
    showBackupRestoreModal,
    currentChartId,
    currentChartList,
  } from "../store";
  import Button from "../shared/Button.svelte";
  import DownloadIcon from "../icons/DownloadIcon.svelte";
  import ResetIcon from "../icons/ResetIcon.svelte";
  import { createEventDispatcher } from "svelte";
  import SettingsIcon from "../icons/SettingsIcon.svelte";
  import SupportIcon from "../icons/SupportIcon.svelte";
  import BugIcon from "../icons/BugIcon.svelte";
  import ChartrLogo from "../icons/ChartrLogoMark.svelte";
  import ChartrLogoText from "../icons/ChartrLogoText.svelte";
  import RestoreIcon from "../icons/RestoreIcon.svelte";
  import Select from "svelte-select";
  import { readOnly } from "../readOnly";
  import DeleteIcon from "../icons/DeleteIcon.svelte";
  import EditIcon from "../icons/EditIcon.svelte";

  let dispatch = createEventDispatcher();

  let iconOnly = false;

  $: {
    if ($screenWidth < 500) {
      iconOnly = true;
    } else {
      iconOnly = false;
    }
  }

  if (localStorage.getItem("currentChartList")) {
    let storedChartList = JSON.parse(localStorage.getItem("currentChartList"));
    if (storedChartList.length > 0) {
      $currentChartList = storedChartList;
    }
  }

  if (localStorage.getItem("currentChartId")) {
    let storedChartId = localStorage.getItem("currentChartId");
    if (storedChartId.length > 0) {
      $currentChartId = storedChartId;
    }
  }

  let chartListItems = $currentChartList.map((chart) => {
    return {
      value: chart.id,
      label: chart.name,
    };
  });

  $: {
    chartListItems = $currentChartList.map((chart) => {
      return {
        value: chart.id,
        label: chart.name,
      };
    });
  }

  let selectedChart = chartListItems.find(
    (chart) => chart.value === $currentChartId
  ) || chartListItems[0];

  $: if (selectedChart) {
    $currentChartId = selectedChart.value;
    localStorage.setItem("currentChartId", $currentChartId);
  }
</script>

<style lang="scss">
  header {
    background: #151c24;
    grid-row: 2 / 3;
    grid-column: 1 / 4;

    display: grid;
    grid-template-columns: 0.85fr 2fr 0.85fr;
    grid-template-rows: 1fr;
  }
  .left {
    display: flex;
    align-items: center;
    background: #11161c;
    padding: 0.5rem 0.75rem;
    justify-content: space-between;
  }
  .logo {
    font-weight: 800;
    font-size: 1.25rem;
    user-select: none;
    fill: #fff;
    display: flex;
    align-items: center;
  }
  :global(.logo :first-child) {
    margin-right: 0.5rem;
    font-size: 1.65rem;
  }
  .center {
    display: flex;
    align-items: center;
    justify-content: center;
  }
  :global(.center .selectContainer) {
    width: 25%;
    --inputColor: #fff;
  }
  .right {
    display: flex;
    align-items: center;
    padding: 0 0.75rem;
  }
  :global(.right > :not(:last-child)),
  :global(.buttons > :not(:last-child)) {
    margin-right: 0.5rem;
  }
  .buttons {
    display: flex;
    margin-left: 1rem;
  }

  @media screen and (max-width: 800px) {
    header {
      grid-template-columns: 1fr;
      grid-template-rows: 1fr 1fr 1fr;
      box-sizing: border-box;
    }
    .left {
      grid-column: 1 / 3;
    }
    .center {
      padding: 0 0.75rem;
      justify-content: flex-start;
      grid-row: 2 / 3;

      :first-child {
        display: none;
      }
    }
    .right {
      justify-content: flex-end;
      grid-row: 3 / 4;
    }
    :global(.center .selectContainer) {
      width: 75%;
    }
  }

  @media screen and (min-width: 1367px) {
    .left {
      padding: 0.5vw 0.75vw;
    }

    .logo {
      font-size: 1.5vw;
    }

    :global(.logo :first-child) {
      font-size: 1.65vw;
      margin-right: 0.5vw;
    }
  }
</style>

<header>
  <div class="left">
    <div class="logo">
      <ChartrLogo />
      <ChartrLogoText />
    </div>
    <div class="buttons">
      <Button
        iconOnly={true}
        outlined={true}
        id="toggle-settings"
        label="Settings">
        <SettingsIcon />
      </Button>
      <Button
        iconOnly={true}
        outlined={true}
        id="toggle-support-modal"
        label="Support">
        <SupportIcon />
      </Button>
      <Button
        iconOnly={true}
        outlined={true}
        id="go-to-issues"
        label="Report Bug/Issue">
        <BugIcon />
      </Button>
    </div>
  </div>
  <div class="center">
    <div>Current Chart:</div>
    <Select
      bind:selectedValue={selectedChart}
      items={chartListItems}
      inputAttributes={{ 'aria-label': 'Current Chart' }}
      isClearable={false}
      isCreatable={false}
      showIndicator={true}
      listAutoWidth={false}
      listPlacement="bottom"
      showChevron={true} />
    <Button
      iconOnly={true}
      outlined={true}
      id="edit-chart-title"
      label="Edit Current Chart Title"
      disabled={readOnly}>
      <EditIcon />
    </Button>
    <Button
      iconOnly={true}
      outlined={true}
      id="remove-current-chart"
      label="Remove Current Chart"
      disabled={readOnly}>
      <DeleteIcon />
    </Button>
  </div>
  <div class="right">
    <Button
      disabled={false}
      label="Download"
      {iconOnly}
      id="download-chart"
      onClick={() => {
        dispatch('download-chart', true);
      }}>
      <DownloadIcon />
    </Button>
    <Button
      label="Reset"
      {iconOnly}
      outlined={true}
      id="reset-chart">
      <ResetIcon />
    </Button>
    <Button
      disabled={false}
      label="Backup Chart"
      iconOnly={true}
      outlined={true}
      id="backup-restore-chart"
      onClick={() => {
        $showBackupRestoreModal = true;
      }}>
      <RestoreIcon />
    </Button>
  </div>
</header>
