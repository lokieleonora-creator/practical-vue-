<template>
  <div>
    <h3>Разложение на множители</h3>
    <input id="n3" type="text">
    <button id="btn3">Разложить</button>
    <div id="out3"></div>
  </div>
</template>

<script>
export default {
  mounted() {
    const btn = document.getElementById('btn3')
    const inp = document.getElementById('n3')
    const out = document.getElementById('out3')

    function fun1() {
      const n = parseInt(inp.value, 10) //читаем строку, превращаем в целое число (дробная часть отбрасывается)

      if (isNaN(n) || n <= 0 || String(n) !== inp.value.trim()) { 
        out.innerHTML = 'Ошибка: введите целое положительное число'
        return
      } //конец проверки, сюда попадаем, если n положительное число

      const divs = [] //найденные множители складываем
      for (let i = 1; i <= n; i++) { //перебор делителей
        if (n % i === 0) {
          divs.push(i)
        }
      }
      out.innerHTML = 'Множители: ' + divs.join(', ') //элементы массива в строку склеиваем
    }

    btn.addEventListener('click', fun1)
  }
}
</script>