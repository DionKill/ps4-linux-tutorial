<script setup>
const invite = 'https://discord.gg/fZQScGvRQb'
</script>

<template>
  <a
    class="discord-bar"
    :href="invite"
    target="_blank"
    rel="noreferrer"
    aria-label="Join the Linux for PS4 Community Discord server"
  >
    <span class="discord-bar__inner">
      <span class="discord-bar__text">PS4 Linux help lives on Discord.</span>
      <span class="discord-bar__link">Join the server</span>
    </span>
  </a>
</template>

<style scoped>
.discord-bar {
  position: relative;
  z-index: 40;
  display: block;
  background: var(--vp-c-bg-alt);
  border-bottom: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-2);
  text-decoration: none;
  transition: background-color 0.2s;
}

.discord-bar:hover {
  background: var(--vp-c-bg-soft);
}

.discord-bar:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: -2px;
}

.discord-bar__inner {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 8px 12px;
  max-width: 1152px;
  min-height: 44px;
  margin: 0 auto;
  padding: 4px 24px;
}

.discord-bar__text {
  font-size: 13px;
  line-height: 1.4;
  color: var(--vp-c-text-2);
}

.discord-bar__link {
  display: inline-flex;
  align-items: center;
  padding: 4px 12px;
  border-radius: 6px;
  background: #5865f2;
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  line-height: 1.4;
}

.discord-bar:hover .discord-bar__link {
  background: #4752c4;
}

@media (min-width: 60rem) {
  :global(:root) {
    --vp-layout-top-height: 44px;
  }

  .discord-bar {
    position: fixed;
    top: 0;
    right: 0;
    left: 0;
    height: 44px;
  }

  .discord-bar__inner {
    flex-wrap: nowrap;
    height: 44px;
    padding: 0 32px;
  }
}
</style>
