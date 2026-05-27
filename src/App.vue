<template>
  <v-layout>
    <v-app-bar border="b" class="ps-4" flat>
      <v-app-bar-nav-icon v-if="$vuetify.display.smAndDown" @click="drawer = !drawer" />

      <v-app-bar-title>Application</v-app-bar-title>

      <template #append>
        <div class="d-flex ga-2 align-center">
          <v-btn color="medium-emphasis" icon="mdi-magnify" />

          <v-btn color="medium-emphasis" icon="mdi-bell-outline" />

          <v-btn color="medium-emphasis" icon="mdi-email-outline">
            <v-badge color="error" content="1" dot>
              <v-icon />
            </v-badge>
          </v-btn>

          <v-divider class="align-self-center" length="24" vertical />

          <v-btn class="me-2" height="48" icon>
            <v-avatar color="surface-light" image="https://cdn.vuetifyjs.com/images/john.png" size="32" />

            <v-menu activator="parent">
              <v-list density="compact" nav>
                <v-list-item append-icon="mdi-cog-outline" link title="Settings" />

                <v-list-item append-icon="mdi-logout" link title="Logout" />
              </v-list>
            </v-menu>
          </v-btn>
        </div>
      </template>
    </v-app-bar>

    <v-navigation-drawer
      v-model="drawer"
      width="280"
    >
      <div class="d-flex align-center pa-4">
        <v-avatar
          class="me-3"
          image="https://vuetifyjs.b-cdn.net/docs/images/logos/v.svg"
          size="32"
        />

        <span class="text-headline-small font-weight-medium">Vuetify</span>
      </div>

      <div class="px-4 py-2">
        <v-text-field
          bg-color="surface-light"
          color="primary"
          density="compact"
          hide-details
          placeholder="Search"
          prepend-inner-icon="mdi-magnify"
          rounded="lg"
          variant="outlined"
        />
      </div>

      <div class="px-2">
        <v-list density="comfortable" nav slim>
          <v-list-subheader class="font-weight-bold">FAVORITES</v-list-subheader>

          <v-list-item
            v-for="(item, i) in favorites"
            :key="i"
            color="primary"
            link
            :prepend-icon="item.icon"
            rounded="lg"
            :title="item.title"
            :value="item.title"
          >
            <template v-if="item.badge" #append>
              <v-badge
                color="error"
                :content="item.badge"
                inline
              />
            </template>
          </v-list-item>
        </v-list>

        <v-list density="comfortable" nav slim>
          <v-list-subheader class="font-weight-bold">APPLICATION</v-list-subheader>

          <v-list-item
            v-for="(item, i) in applications"
            :key="i"
            link
            :prepend-icon="item.icon"
            rounded="lg"
            :title="item.title"
          />
        </v-list>
      </div>

      <template #append>
        <v-divider />

        <div class="pa-4 d-flex ga-2 justify-space-around">
          <v-btn
            v-for="(item, i) in appendItems"
            :key="i"
            border
            height="32"
            :icon="item.icon"
            rounded="lg"
            size="small"
            variant="text"
            width="32"
          >
            <v-icon color="medium-emphasis" />
          </v-btn>
        </div>
      </template>
    </v-navigation-drawer>

    <v-main>
      <div class="pa-4">
        <v-sheet
          border="dashed md"
          color="surface-light"
          height="800"
          rounded="lg"
          width="100%"
        />
      </div>
    </v-main>
  </v-layout>
</template>

<script setup>
  import { shallowRef } from 'vue'

  const drawer = shallowRef(true)

  const favorites = [
    {
      icon: 'mdi-view-dashboard-outline',
      title: 'Dashboard',
    },
    {
      icon: 'mdi-bookmark-outline',
      title: 'Bookmarks',
    },
    {
      icon: 'mdi-file-document-outline',
      title: 'Reports',
      badge: '3',
    },
    {
      icon: 'mdi-account-group-outline',
      title: 'Team',
    },
    {
      icon: 'mdi-message-outline',
      title: 'Messages',
      badge: '5',
    },
  ]

  const applications = [
    {
      icon: 'mdi-folder-outline',
      title: 'Projects',
    },
    {
      icon: 'mdi-chart-line',
      title: 'Performance',
    },
  ]

  const appendItems = [
    {
      icon: 'mdi-account-circle',
      value: 'profile',
    },
    {
      icon: 'mdi-view-grid',
      value: 'apps',
    },
    {
      icon: 'mdi-github',
      value: 'github',
    },
    {
      icon: 'mdi-logout',
      value: 'logout',
    },

  ]
</script>
