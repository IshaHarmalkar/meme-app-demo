<template>
  <q-page class="q-pa-md bg-beige">
    <div class="q-mb-xl text-center">
      <h1 class="text-h4 text-primary">MEME TREASURE BOX</h1>
    </div>

    <q-card class="q-mb-lg">
      <q-card-section class="flat">
        <h2 class="text-h5 text-bold text-brown">Why?</h2>
        <ol class="q-pl-lg">
          <li class="q-mb-sm">
            Do you spend hours processing memes? Yet, when the moment comes, you have no quick
            access to those gems that could explain your 2-page feelings with a single image?
          </li>
          <li class="q-mb-sm">
            Worry not, now we have <strong>Meme Treasure</strong>. It’s your personal vault / stash
            / hoard for memes that you have approved.
          </li>
          <li class="q-mb-sm">
            No more wasting 5 minutes searching through your gallery to find *that* meme—Meme
            Treasure Box is here to help!
          </li>
          <li class="q-mb-sm">
            No more annoyance anymorequasar. Meme Treasure is your armor for every online
            interaction. No more staying silent, flustered, or sending random flower emojis.
          </li>
          <li>Are you ready?</li>
        </ol>
      </q-card-section>
    </q-card>

    <q-card class="q-mb-lg">
      <q-card-section>
        <h2 class="text-h5 text-bold text-brown">How This Works</h2>
        <ol class="q-pl-lg">
          <li class="q-mb-sm">Connect your Pinterest account.</li>
          <li class="q-mb-sm">Provide access to your meme board.</li>
          <li class="q-mb-sm">We auto-sync your memes daily to local storage .</li>
        </ol>
        <p class="text-caption q-mt-md">
          If your favorite app isn't supported yet, just shoot us an email. We'll add it to our
          waitlist of features.
        </p>
      </q-card-section>
    </q-card>

    <q-card class="">
      <q-card-section>
        <h2 class="text-h6 text-bold text-brown">How This Works</h2>
        <ul class="q-pl-lg">
          <li class="q-mb-xs">Connect to your Pinterest board</li>
          <li class="q-mb-xs">Run a scheduler every day</li>
          <li class="q-mb-xs">Add new pins to local storage</li>
          <li>
            May add this feature | Process the pins → add context, tags, emotions -> organize ->
            easy to find
          </li>
        </ul>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script>
export default {
  name: 'AboutPage',
}
</script>

<style scoped>
ol {
  list-style: decimal;
}
ul {
  list-style: disc;
}
</style>
