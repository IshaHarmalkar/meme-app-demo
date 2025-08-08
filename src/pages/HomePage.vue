<template>
  <q-page class="q-ma-none">
    <div class="here-container">
      <q-section class="example-row-equal-width">
        <div class="row bg-secondary">
          <div class="col text-center flex flex-center">
            <div class="retro-text text-brown">
              MEME TREASURE BOX
              <div>
                <q-btn flat label="START" class="primary-btn"></q-btn>
              </div>
            </div>
          </div>
          <div class="col bg-secondary mobile-hide">
            <div>
              <q-img src="/dragon.png" />
            </div>
          </div>
        </div>
      </q-section>
    </div>
  </q-page>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
.primary-btn {
  color: white;
  background-color: $primary;
}
.primary-btn:hover {
  background-color: white;
  color: $primary;
  border: 1px solid $primary;
}
</style>
