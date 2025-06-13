<template>
  <div>
    <Tabs>
      <Item name="one" title="one">
        <div>one</div>
      </Item>
      <Item name="two" title="two">
        <div>two</div>
      </Item>
    </Tabs>
  </div>
</template>

<script>
import Tabs from './tabs.vue'
import Item from './item.vue'

export default {
  components: {
    Tabs,
    Item
  }
}
</script>
