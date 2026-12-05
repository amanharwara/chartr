<script>
  import {
    currentChartList,
    currentChartId,
  } from "../../store";
  import TierItem from "./TierItem.svelte";

  export let tier;

</script>

<style lang="scss">
  .tier {
    display: flex;
    width: 100%;
  }
  .tier-label {
    font-size: 1.35rem;
    padding: 1rem 1.35rem;
    color: #000;
    font-weight: 700;
    min-width: 1rem;
    text-align: center;
  }
  .tier-content {
    flex-grow: 2;
    display: flex;
    flex-wrap: wrap;
  }
  .label-s {
    background: #f86e6e;
  }
  .label-a {
    background: #eba667;
  }
  .label-b {
    background: #ebe967;
  }
  .label-c {
    background: #a2eb67;
  }
  .label-d {
    background: #67b0eb;
  }
  .label-e {
    background: #6769eb;
  }
  .label-f {
    background: #c167eb;
  }
</style>

<div class="tier" id="tier_{tier}">
  <div class="tier-label label-{tier}">{tier.toUpperCase()}</div>
  <div class="tier-content">
    {#each $currentChartList[$currentChartList.findIndex((chart) => chart.id === $currentChartId)].tierList[`tier_${tier}`] as item}
      <TierItem {item} />
    {/each}
  </div>
</div>
