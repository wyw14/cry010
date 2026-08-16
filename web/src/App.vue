<script setup lang="ts">const modules = ["题库组卷", "考试快照", "幂等交卷", "人工批阅", "错题与统计"]</script>
<template><main><h1>在线考试与刷题系统</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>
