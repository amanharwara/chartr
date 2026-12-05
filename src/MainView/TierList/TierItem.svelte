<script>
  export let item = {};
</script>

<style lang="scss">
  .item {
    position: relative;
    display: flex;
  }

  img {
    max-width: 6rem;
  }

  @media screen and (min-width: 1367px) {
    img {
      max-width: 6vw;
    }
  }
</style>

<div class="item" id={'item-' + item.id}>
  <img
    src={item.src || item.img_url}
    alt={item.title}
    title={item.title}
    id={item.id}
    draggable={false} />
</div>
