<script setup>
import { getCurrentInstance, useAttrs } from 'vue';

const props = defineProps({
  onPropEvent: Function,
})
const emit = defineEmits(['emit-event'])
const attrs = useAttrs()
const instance = getCurrentInstance()

console.log('props:', {...props})
console.log('attrs:', {...attrs})
console.log('instance.vnode.props:', {...instance.vnode.props})
</script>

<template>
  <div>attrs.onAttrEvent: {{ typeof attrs.onAttrEvent }}</div>
  <div>props.onPropEvent: {{ typeof props.onPropEvent }}</div>
  <div>vnode.props.onEmitEvent: {{ typeof instance.vnode.props.onEmitEvent }}</div>
</template>
