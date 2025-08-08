<template>
  <q-layout view="lHh Lpr lFf">
    <q-drawer v-model="leftDrawerOpen" side="left" bordered class="bg-primary text-white">
      <q-list>
        <q-item v-for="link in linksList" :key="link.name" clickable :to="link.path">
          <q-item-section>{{ link.name }}</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-header class="bg-primary">
      <q-toolbar>
        <!-- Menuicon on smaller screens -->
        <q-btn flat dense round icon="menu" class="xs" @click="toggleLeftDrawer" />

        <q-toolbar-title class="">
          <span> Meme Treasure</span>
        </q-toolbar-title>

        <!-- header links -->
        <div class="q-gutter-sm orientation-landscape">
          <q-btn
            v-for="link in linksList"
            :key="link.name"
            :to="link.path"
            flat
            class="text-white"
            :label="link.name"
          />
        </div>

        <!-- Profile -->
        <!-- <div>
          <q-avatar class="cursor pointer q-ml-md">
            <q-icon name="account_circle" size="28px" />
          </q-avatar>
        </div> -->
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="text-white text-center q-pa-sm q-mma-none">
      <div class="text-caption">© 2025 Meme Treasure • All Rights Reserved</div>
    </q-footer>
  </q-layout>
</template>

<script>
import { defineComponent } from 'vue'

const linksList = [
  {
    name: 'Home',
    path: '/home',
  },
  {
    name: 'About',
    path: '/about',
  },
  // {
  //   name: 'Tags',
  //   path: '/tags',
  // },

  {
    name: 'Privacy',
    path: '/privacy',
  },
]

export default defineComponent({
  name: 'MainLayout',

  components: {},

  data() {
    return {
      linksList,
      leftDrawerOpen: false,
    }
  },

  methods: {
    toggleLeftDrawer() {
      this.leftDrawerOpen = !this.leftDrawerOpen
    },
  },
})
</script>
