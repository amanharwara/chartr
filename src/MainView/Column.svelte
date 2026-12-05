<script>
  export let row_index;
  export let column_index;
  export let current_list;
  export let gap;
</script>

<style lang="scss">
  .column {
    background: transparent;
    width: var(--item-size);
    height: var(--item-size);
    min-width: var(--item-size);
    min-height: var(--item-size);
    max-width: var(--item-size);
    max-height: var(--item-size);
    margin-right: 5px;
    user-select: none;
    position: relative;

    &:last-child {
      margin-right: 0 !important;
    }

    &:focus {
      outline: 2px solid #155ab6;
    }
  }
  .empty {
    background: #fff;
  }
  @media screen and (max-width: 540px) {
    :root {
      --item-scale: 38vw;
    }
  }
  @media screen and (max-width: 380px) {
    :root {
      --item-scale: 35vw;
    }
  }
  @media screen and (min-width: 540px) and (max-width: 1024px) {
    :root {
      --item-scale: 20vw;
    }
  }
</style>

<div
  class="column"
  id="column-{row_index}-{column_index}"
  style="margin-right: {gap}px;"
  data-row_index={row_index}
  data-column_index={column_index}
  class:empty={!current_list[row_index][column_index]}>
  {#if current_list[row_index] && current_list[row_index][column_index]}
    <img
      src={current_list[row_index][column_index].img_url}
      alt={current_list[row_index][column_index].title}
      data-artist={current_list[row_index][column_index].artist}
      data-album={current_list[row_index][column_index].album}
      id={current_list[row_index][column_index].id}
      draggable={false} />
  {/if}
</div>
