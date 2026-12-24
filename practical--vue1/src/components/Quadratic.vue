<template>
  <div>
    <h3>ax² + bx + c = 0</h3>
    <input id="a2" type="text">
    <input id="b2" type="text">
    <input id="c2" type="text">
    <button id="btn2">Решить</button>
    <div id="out2"></div>
  </div>
</template>

<script>
export default { //Экспортируем объект компонента по умолчанию. Это то, что заберёт App.vue через import Quadratic from './components/Quadratic.vue'
  mounted() {  //Хук жизненного цикла Vue- функция, которую Vue вызывает в определённый момент жизни компонента
    const btn = document.getElementById('btn2')
    const inpA = document.getElementById('a2')
    const inpB = document.getElementById('b2')
    const inpC = document.getElementById('c2')
    const out = document.getElementById('out2')

    function fun1() {
      const a = parseFloat(inpA.value)
      const b = parseFloat(inpB.value)
      const c = parseFloat(inpC.value)

      if (isNaN(a) || isNaN(b) || isNaN(c)) {
        out.innerHTML = 'Ошибка: введите числа'
        return
      }
      if (a === 0) {
        out.innerHTML = 'Ошибка: a не может быть 0'
        return
      }

      const D = b * b - 4 * a * c

      if (D < 0) {
        out.innerHTML = 'Корней нет'
      } else if (D === 0) {
        const x = -b / (2 * a)
        out.innerHTML = 'x = ' + x
      } else {
        const x1 = (-b + Math.sqrt(D)) / (2 * a)
        const x2 = (-b - Math.sqrt(D)) / (2 * a)
        out.innerHTML = 'x1 = ' + x1 + '; x2 = ' + x2
      }
    }

    btn.addEventListener('click', fun1)
  }
}
</script>