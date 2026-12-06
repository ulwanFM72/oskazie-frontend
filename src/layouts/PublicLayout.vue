<script setup>
import { APP_NAME, SCHOOL_NAME } from '@/config';
import logoOsis from '@/assets/logo-osis.png';
</script>

<template>
  <div class="osk-public">
    <header class="osk-public-header">
      <RouterLink :to="{ name: 'admin-login' }" class="osk-logo-link" aria-label="Masuk administrator">
        <img :src="logoOsis" class="osk-logo" alt="Logo OSIS" />
      </RouterLink>
      <div>
        <div class="fw-bold lh-1">{{ APP_NAME }}</div>
        <small class="text-muted">Pemilihan Ketua &amp; Wakil Ketua OSIS {{ SCHOOL_NAME }}</small>
      </div>
    </header>

    <main class="osk-public-main">
      <RouterView />
    </main>

    <footer class="osk-public-footer">
      <small class="text-muted">
        &copy; 2026 - 2027
        <a href="https://www.instagram.com/ulwan_fm?dmpr=MXZpZzE5N2t4a3htdg==" target="_blank" rel="noopener noreferrer" class="text-muted fw-semibold text-decoration-none">Ulwan</a>
        | All Rights Reserved.
      </small>
    </footer>
  </div>
</template>
