<template>
  <div data-testid="handler-calls">
    {{ JSON.stringify(calls) }}
  </div>
</template>

<script setup>
const calls = ref([])
const { $api } = useNuxtApp()

$api.addHandler('onRequest', () => calls.value.push('global-request'))
$api.addHandler('onResponse', () => calls.value.push('global-response'))

await $api('https://jsonplaceholder.typicode.com/todos/1', {
  onRequest: () => calls.value.push('local-request'),
  onResponse: () => calls.value.push('local-response'),
})
</script>
