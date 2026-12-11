<script setup lang="ts">
import { data as grants } from '@data/grants.data'
</script>

<template>
  <section id="funding" class="utk-section utk-home-grants vp-raw">
    <div class="utk-container">
      <header class="utk-section-header">
        <h2 class="utk-section-title">Funded Projects</h2>
        <div class="utk-section-divider" aria-hidden="true" />
      </header>
      <ul class="utk-grants">
        <li v-for="grant in grants" :key="grant.title" class="utk-grant">
          <div class="utk-grant-meta">
            <span>
              {{ grant.funder }}
              <a v-if="grant.awardUrl" :href="grant.awardUrl" target="_blank" rel="noopener">#{{ grant.award }}</a>
            </span>
            <span v-if="grant.years">{{ grant.years }}</span>
          </div>
          <template v-if="grant.name">
            <a v-if="grant.url" class="utk-grant-name" :href="grant.url" target="_blank" rel="noopener">{{ grant.name }}</a>
            <span v-else class="utk-grant-name">{{ grant.name }}</span>
            <p class="utk-grant-title">{{ grant.title }}</p>
          </template>
          <template v-else>
            <a v-if="grant.url" class="utk-grant-name" :href="grant.url" target="_blank" rel="noopener">{{ grant.title }}</a>
            <p v-else class="utk-grant-name">{{ grant.title }}</p>
          </template>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.utk-home-grants {
  scroll-margin-top: var(--vp-nav-height);
}

.utk-grants {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 420px), 1fr));
  gap: 12px 16px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.utk-grant {
  padding: 16px 20px;
  border: 1px solid var(--vp-c-divider);
  border-radius: var(--utk-radius);
  background: var(--vp-c-bg-soft);
}

.utk-grant-meta {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--vp-c-text-2);
}

.utk-grant-meta a {
  color: var(--vp-c-brand-1);
  text-decoration: none;
}

.utk-grant-name {
  display: block;
  margin: 6px 0 0;
  font-size: 1.05rem;
  line-height: 1.45;
  font-weight: 800;
  color: var(--vp-c-text-1);
  text-decoration: none;
}

a.utk-grant-name {
  display: inline-block;
  color: var(--vp-c-brand-1);
}

.utk-grant-meta a:hover,
a.utk-grant-name:hover {
  text-decoration: underline;
}

.utk-grant-title {
  margin: 4px 0 0;
  font-size: 0.92rem;
  line-height: 1.5;
  color: var(--vp-c-text-1);
}
</style>
