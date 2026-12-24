<template>
  <div class="app">
    <div class="menu">
      <button id="menu1">Линейное</button>
      <button id="menu2">Квадратное</button>
      <button id="menu3">Множители</button>
      <button id="menu4">Счисление</button>
    </div>

    <div class="panel">
      <Linear    v-if="current === 1" />
      <Quadratic v-if="current === 2" />
      <Factorization     v-if="current === 3" />
      <Converter     v-if="current === 4" />
    </div>
  </div>
</template>

<script>
import Linear from './components/Linear.vue'
import Quadratic from './components/Quadratic.vue'
import Factorization from './components/Factorization.vue'
import Converter from './components/Converter.vue'

export default { //экспорт объектов
  components: { //регистрация
    Linear,
    Quadratic,
    Factorization,
    Converter
  },
  data() {
    return {
      current: 1 //переключатель v-if, можно поменять в mounted
    }
  },
  mounted() {
    const self = this //ссылка на объект, внутри которого выполняется код (компонент App.vue)

    const m1 = document.getElementById('menu1')
    const m2 = document.getElementById('menu2')
    const m3 = document.getElementById('menu3')
    const m4 = document.getElementById('menu4')

    m1.addEventListener('click', function () { self.current = 1 })
    m2.addEventListener('click', function () { self.current = 2 })
    m3.addEventListener('click', function () { self.current = 3 })
    m4.addEventListener('click', function () { self.current = 4 })
  }
}
</script>