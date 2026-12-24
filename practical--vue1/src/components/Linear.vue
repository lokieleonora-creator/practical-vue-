<template>
  <div>
    <h3>ax + b = 0</h3>
    <input id="a1" type="text">
    <input id="b1" type="text">
    <button id="btn1">Решить</button>
    <div id="out1"></div>
  </div>
</template>

<script>
export default {
  mounted() {
    const btn = document.getElementById('btn1')
    const inpA = document.getElementById('a1')
    const inpB = document.getElementById('b1')
    const out = document.getElementById('out1')

    function fun1() {
      const a = parseFloat(inpA.value) //превращаем число в строку с плавающей точкой
      const b = parseFloat(inpB.value)

      if (isNaN(a) || isNaN(b)) {
        out.innerHTML = 'Ошибка: введите числа'
        return
      }
      if (a === 0) {
        if (b === 0) {
          out.innerHTML = 'Бесконечно много решений'
        } else { //Иначе b не равно 0, уравнение b = 0 невозможно
          out.innerHTML = 'Решений нет'
        }
        return
      }
      out.innerHTML = 'x = ' + (-b / a)
    }

    btn.addEventListener('click', fun1)
  }
}
</script>