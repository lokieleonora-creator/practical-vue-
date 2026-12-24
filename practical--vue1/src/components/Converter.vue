<template>
  <div>
    <h3>Перевод систем счисления</h3>
    <input id="num4" type="text">
    <select id="from4">
      <option value="2">2</option>
      <option value="3">3</option>
      <option value="8">8</option>
      <option value="10" selected>10</option>
      <option value="16">16</option>
    </select>
    <select id="to4">
      <option value="2">2</option>
      <option value="3">3</option>
      <option value="8">8</option>
      <option value="10" selected>10</option>
      <option value="16">16</option>
    </select>
    <button id="btn4">Перевести</button>
    <div id="out4"></div>
  </div>
</template>

<script>
export default {
  mounted() {
    const btn = document.getElementById('btn4')
    const inp = document.getElementById('num4')
    const from = document.getElementById('from4')
    const to = document.getElementById('to4')
    const out = document.getElementById('out4')

    function fun1() {
      const raw = inp.value.trim() //читаем строку из поля, убираем пробелы
      const f = parseInt(from.value, 10)
      const t = parseInt(to.value, 10)

      if (raw === '') {
        out.innerHTML = 'Ошибка: введите число'
        return
      }

      const neg = raw.startsWith('-') //проверяет, начинается ли строка с минуса. neg = true, если число отрицательное
      const body = neg ? raw.slice(1) : raw //если тру, то берём строку без первого символа, иначе берём целиком строку

      
      let valid = true //предполагаем что ввод корректный
      for (let i = 0; i < body.length; i++) {
        const ch = body[i].toLowerCase() //символ в нижний регистр
        let digit //Сюда положим цифру, соответствующую символу
        if (ch >= '0' && ch <= '9') digit = ch.charCodeAt(0) - 48 //Если символ цифра от 0 до 9: charCodeAt(0) даёт код символа '0' - 48, '1' - 49, ...
        else if (ch >= 'a' && ch <= 'f') digit = ch.charCodeAt(0) - 87
        else valid = false

        if (digit === undefined || digit >= f) valid = false
      }

      if (!valid) {
        out.innerHTML = 'Ошибка: неверный ввод для системы ' + f
        return
      }

      // перевод в десятичную вручную через цикл
      let dec = 0 //Переменная для десятичного значения начинаем с нуля
      for (let i = 0; i < body.length; i++) {
        const ch = body[i].toLowerCase()
        let digit
        if (ch >= '0' && ch <= '9') digit = ch.charCodeAt(0) - 48
        else digit = ch.charCodeAt(0) - 87
        dec = dec * f + digit //Формула перевода в десятичную схема Горнера
      }

      // перевод из десятичной в t 
      let res = ''
      if (dec === 0) {
        res = '0'
      } else {
        let num = dec
        while (num > 0) {
          const rem = num % t
          if (rem < 10) res = rem + res
          else res = String.fromCharCode(55 + rem) + res
          num = Math.floor(num / t)
        }
      }

      if (neg && dec !== 0) res = '-' + res

      out.innerHTML = 'Результат: ' + res
    }

    btn.addEventListener('click', fun1)
  }
}
</script>