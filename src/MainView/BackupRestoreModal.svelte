<script>
  import BackupIcon from "../icons/BackupIcon.svelte";
  import RestoreIcon from "../icons/RestoreIcon.svelte";
  import { saveAs } from "file-saver";
  import Button from "../shared/Button.svelte";
  import Modal from "../shared/Modal.svelte";
  import {
    showBackupRestoreModal,
    currentChartList,
    currentChartId,
  } from "../store";

  const backupChart = () => {
    let currentIndex = $currentChartList.findIndex(
      (chart) => chart.id === $currentChartId
    );

    let backupJSON = $currentChartList[currentIndex];

    backupJSON = JSON.stringify(backupJSON);

    saveAs(
      new Blob([backupJSON], { type: "application/json" }),
      `${$currentChartList[currentIndex].name
        .toLowerCase()
        .replaceAll(/\W/g, "-")}-backup.json`
    );
  };
</script>

<style lang="scss">
  a {
    color: #a8d5ff;
  }

  .buttons {
    display: flex;
  }
</style>

<Modal
  title="Backup Chart"
  id="backup-chart-modal"
  visible={$showBackupRestoreModal}
  closeModal={() => ($showBackupRestoreModal = false)}>
  <div class="buttons">
    <Button label="Backup Chart" id="backup-chart" disabled={false} onClick={backupChart}>
      <BackupIcon />
    </Button>
    <Button label="Restore Chart" id="restore-chart">
      <RestoreIcon />
    </Button>
  </div>
  <p>Restore is disabled. Move to <a href="https://topchart.amanharwara.com">Topchart</a> to continue editing.</p>
</Modal>
