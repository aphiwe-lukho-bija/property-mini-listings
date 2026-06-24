<template>
  <router-view />
</template>

<style>
:root { --brand: #0ea5e9; }
* { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; background: #f8fafc; margin: 0; color: #0f172a; }
.container { max-width: 1200px; margin: 0 auto; padding: 32px 16px; }
header { text-align: center; margin-bottom: 28px; }
h1 { color: var(--brand); margin: 0 0 8px; font-size: 2.2rem; }
.controls { display: flex; gap: 12px; justify-content: center; margin-top: 16px; flex-wrap: wrap; }
.search { padding: 12px 16px; border: 1px solid #cbd5e1; border-radius: 10px; width: 320px; max-width: 100%; font-size: 16px; }
button { padding: 12px 18px; border: 1px solid var(--brand); background: var(--brand); color: white; border-radius: 10px; cursor: pointer; font-weight: 600; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 24px; }
</style>