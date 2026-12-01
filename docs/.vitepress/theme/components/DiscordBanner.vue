<script setup>
const invite = 'https://discord.gg/fZQScGvRQb'
</script>

<template>
  <section class="discord-banner" aria-labelledby="discord-banner-title">
    <div class="discord-banner__mark" aria-hidden="true">
      <svg viewBox="0 0 24 24" role="img" focusable="false">
        <path
          fill="currentColor"
          d="M20.317 4.37a19.79 19.79 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.865-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.319 13.58.099 18.058a.082.082 0 0 0 .031.056 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.873-1.295 1.226-1.994a.076.076 0 0 0-.041-.106 13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128c.126-.094.252-.192.372-.291a.074.074 0 0 1 .077-.011c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.099.246.198.373.292a.077.077 0 0 1-.006.128 12.3 12.3 0 0 1-1.873.891.077.077 0 0 0-.041.107c.36.698.772 1.363 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.055c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.029ZM8.02 15.331c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.211 0 2.176 1.096 2.157 2.419 0 1.334-.956 2.419-2.157 2.419Zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.211 0 2.176 1.096 2.157 2.419 0 1.334-.946 2.419-2.157 2.419Z"
        />
      </svg>
    </div>

    <div class="discord-banner__body">
      <h2 id="discord-banner-title" class="discord-banner__title">Stuck on a step?</h2>
      <p class="discord-banner__text">
        The Linux for PS4 Community server is where people debug these installs.
      </p>
    </div>

    <a class="discord-banner__action" :href="invite" target="_blank" rel="noreferrer">
      Join the Discord
    </a>
  </section>
</template>

<style scoped>
.discord-banner {
  display: flex;
  align-items: center;
  gap: 16px;
  max-width: 1152px;
  margin: 0 auto 64px;
  padding: 20px 24px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
}

.discord-banner__mark {
  display: flex;
  flex-shrink: 0;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: 10px;
  background: #5865f2;
  color: #fff;
}

.discord-banner__mark svg {
  width: 24px;
  height: 24px;
}

.discord-banner__body {
  flex: 1;
  min-width: 0;
}

.discord-banner__title {
  margin: 0 0 4px;
  border: 0;
  padding: 0;
  font-size: 18px;
  font-weight: 600;
  line-height: 1.4;
  color: var(--vp-c-text-1);
}

.discord-banner__text {
  margin: 0;
  font-size: 14px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

.discord-banner__action {
  display: inline-flex;
  flex-shrink: 0;
  align-items: center;
  justify-content: center;
  min-height: 44px;
  padding: 0 18px;
  border-radius: 8px;
  background: #5865f2;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  line-height: 1.4;
  text-decoration: none;
  transition: background-color 0.2s;
}

.discord-banner__action:hover {
  background: #4752c4;
}

.discord-banner__action:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 2px;
}

@media (max-width: 48rem) {
  .discord-banner {
    flex-direction: column;
    align-items: flex-start;
    margin: 0 16px 48px;
  }

  .discord-banner__action {
    width: 100%;
    text-align: center;
  }
}
</style>
