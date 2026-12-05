<script>
  import { readOnly } from "../../readOnly";
  import { currentChartList, currentChartId } from "../../store";
  import ChartOption from "../../shared/ChartOption.svelte";
  import Select from "svelte-select";
  export let style;

  const tracksStyleItems = [
    { value: "top_5", label: "Top 5" },
    { value: "top_10", label: "Top 10" },
  ];

  $: tracksStyle = tracksStyleItems.find(
    (item) =>
      item.value ===
      $currentChartList[
        $currentChartList.findIndex((chart) => chart.id === $currentChartId)
      ].spotifyOptions.tracks_style
  );

  const timeRangeItems = [
    { value: "short_term", label: "Last 4 Weeks" },
    { value: "medium_term", label: "Last 6 Months" },
    { value: "long_term", label: "All Time" },
  ];

  $: timeRange = timeRangeItems.find(
    (item) =>
      item.value ===
      $currentChartList[
        $currentChartList.findIndex((chart) => chart.id === $currentChartId)
      ].spotifyOptions.time_range
  );

</script>

<style lang="scss">
  .tracks_style_select {
    margin-bottom: 0.75rem;
  }
</style>

{#if style === 'spotify_top_tracks'}
  <div class="tracks_style_select">
    <label for="tracks_style">Style:</label>
    <Select
      isDisabled={readOnly}
      bind:selectedValue={tracksStyle}
      items={tracksStyleItems}
      inputAttributes={{ id: 'tracks_style' }}
      isClearable={false}
      isSearchable={false}
      showIndicator={true}
      listAutoWidth={false}
      showChevron={true} />
  </div>
{/if}
<ChartOption
  type="text"
  label="Background:"
  labelFor="bg-color"
  bind:value={$currentChartList[$currentChartList.findIndex((chart) => chart.id === $currentChartId)].spotifyOptions.background} />
<ChartOption
  type="text"
  label="Foreground:"
  labelFor="fg-color"
  bind:value={$currentChartList[$currentChartList.findIndex((chart) => chart.id === $currentChartId)].spotifyOptions.foreground} />
<div class="time_range_select">
  <label for="time_range">Time Range:</label>
  <Select
    isDisabled={readOnly}
    bind:selectedValue={timeRange}
    items={timeRangeItems}
    inputAttributes={{ id: 'time_range' }}
    isClearable={false}
    isSearchable={false}
    showIndicator={true}
    listAutoWidth={false}
    showChevron={true} />
</div>
