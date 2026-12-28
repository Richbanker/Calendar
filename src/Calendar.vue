<template>
  <div class="kalendar">
    <div class="zagolovok">
      <button type="button" @click="pred_mes" class="knopka" :aria-label="yazik === 'ru' ? 'Предыдущий месяц' : 'Previous month'">&lt;</button>
      <span class="mes_god">{{ tekushiy_mes }} {{ tekushiy_god }}</span>
      <button type="button" @click="sled_mes" class="knopka" :aria-label="yazik === 'ru' ? 'Следующий месяц' : 'Next month'">&gt;</button>
    </div> 
    <div class="dni_nedeli">
      <span v-for="den in dni_nedeli" :key="den" class="den_nedeli">{{ den }}</span>
    </div>
    
    <div class="setka_dney">
      <button
        v-for="den in setka" 
        :key="den.key"
        type="button"
        :disabled="den.drugoy_mes"
        :aria-label="format_data(den.data)"
        :aria-pressed="den.aktivniy"
        @click="vybrat_den(den)"
        :class="['den_kalendarya', { 
          'drugoy_mes': den.drugoy_mes,
          'aktivniy': den.aktivniy,
          'segodnya': den.segodnya
        }]"
      >
        {{ den.chislo }}
      </button>
    </div>
    
    <div class="yazik">
      <button type="button" :aria-pressed="yazik === 'ru'" @click="smенить_язык('ru')" :class="{ aktivniy: yazik === 'ru' }">RU</button>
      <button type="button" :aria-pressed="yazik === 'en'" @click="smенить_язык('en')" :class="{ aktivniy: yazik === 'en' }">EN</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calendar',
  props: {
    nachalnayaData: {
      type: String,
      default: null
    }
  },
  data() {
    return {
      tekushiy_data: new Date(),
      yazik: 'ru',
      perevody: {
        ru: {
          mesyatsy: [
            'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
            'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
          ],
          dni: ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб']
        },
        en: {
          mesyatsy: [
            'Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
            'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
          ],
          dni: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']
        }
      }
    }
  },
  computed: {
    tekushiy_mes() {
      return this.perevody[this.yazik].mesyatsy[this.tekushiy_data.getMonth()]
    },
    tekushiy_god() {
      return this.tekushiy_data.getFullYear()
    },
    dni_nedeli() {
      return this.perevody[this.yazik].dni
    },
    setka() {
      const pervый_день = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth(), 1)
      const posledniy_den = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth() + 1, 0)
      const pervый_день_nedeli = pervый_день.getDay()
      const kolichestvo_dney = posledniy_den.getDate()
      
      const setka = []
      
      for (let i = pervый_день_nedeli - 1; i >= 0; i--) {
        const data = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth(), 0)
        const chislo = data.getDate() - i
        setka.push({
          key: `prev-${chislo}`,
          chislo: chislo,
          data: new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth() - 1, chislo),
          drugoy_mes: true,
          aktivniy: false,
          segodnya: false
        })
      }
      for (let i = 1; i <= kolichestvo_dney; i++) {
        const data = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth(), i)
        const segodnya = this.сегодняшняя_дата(data)
        const aktivniy = this.активная_дата(data)
        
        setka.push({
          key: `current-${i}`,
          chislo: i,
          data: data,
          drugoy_mes: false,
          aktivniy: aktivniy,
          segodnya: segodnya
        })
      }
      const ostalosь_ячеек = 42 - setka.length
      for (let i = 1; i <= ostalosь_ячеек; i++) {
        setka.push({
          key: `next-${i}`,
          chislo: i,
          data: new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth() + 1, i),
          drugoy_mes: true,
          aktivniy: false,
          segodnya: false
        })
      }
      return setka
    }
  },
  mounted() {
    if (this.nachalnayaData) {
      this.ustanovit_nachalnuyu_datу()
    }
  },
  methods: {
    ustanovit_nachalnuyu_datу() {
      const [god, mes, den] = this.nachalnayaData.split('-')
      this.tekushiy_data = new Date(parseInt(god, 10), parseInt(mes, 10) - 1, parseInt(den, 10))
    },
    pred_mes() {
      this.tekushiy_data = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth() - 1, 1)
    },
    
    sled_mes() {
      this.tekushiy_data = new Date(this.tekushiy_data.getFullYear(), this.tekushiy_data.getMonth() + 1, 1)
    },
    vybrat_den(den) {
      if (den.drugoy_mes) return
      
      this.tekushiy_data = new Date(den.data)
      this.$emit('vybrannaya-data', this.format_data(den.data))
    },
    format_data(data) {
      const god = data.getFullYear()
      const mes = String(data.getMonth() + 1).padStart(2, '0')
      const den = String(data.getDate()).padStart(2, '0')
      return `${god}-${mes}-${den}`
    },  
    сегодняшняя_дата(data) {
      const segodnya = new Date()
      return data.getDate() === segodnya.getDate() && 
             data.getMonth() === segodnya.getMonth() && 
             data.getFullYear() === segodnya.getFullYear()
    },
    активная_дата(data) {
      return this.tekushiy_data.getDate() === data.getDate() && 
             this.tekushiy_data.getMonth() === data.getMonth() && 
             this.tekushiy_data.getFullYear() === data.getFullYear()
    },
    smенить_язык(noviy_yazik) {
      this.yazik = noviy_yazik
    }
  }
}
</script>
<style scoped>
.kalendar {
  position: relative;
  box-sizing: border-box;
  width: 100%;
  max-width: 32rem;
  margin-inline: auto;
  padding: clamp(12px, 4vw, 26px);
  color: #2f2922;
  background: linear-gradient(155deg, #fffdfa, #faf0dc);
  border: 1px solid #c8b58c;
  border-top: 5px solid #6b4230;
  border-radius: 12px 12px 8px 8px;
  box-shadow: 0 3px 0 #e7d8b7, 0 5px 0 #c6b58c, 0 14px 30px #38221938;
}
.kalendar::before, .kalendar::after {
  content: '';
  position: absolute;
  top: -11px;
  left: 21%;
  width: 10px;
  height: 23px;
  border-radius: 8px;
  pointer-events: none;
  background: linear-gradient(90deg, #5c534a, #e1d6c3 38%, #a4947b 70%, #494238);
  box-shadow: 0 2px 3px #21170d70;
}
.kalendar::after { left: auto; right: 21%; }
.zagolovok {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr) auto;
  gap: 8px;
  align-items: center;
  text-align: center;
  margin-bottom: 12px;
}
.mes_god {
  font: 700 clamp(1.1rem, 3.8vw, 1.65rem)/1.15 Georgia, serif;
  overflow-wrap: anywhere;
}
.knopka, .yazik button {
  min-height: 44px;
  min-width: 44px;
  padding: 5px 8px;
  color: #493324;
  border: 1px solid #9c8060;
  border-radius: 7px;
  background: linear-gradient(#fffdf5, #e8dcc5);
  box-shadow: 0 2px 0 #b5a286;
  font: 700 .88rem/1.1 system-ui, sans-serif;
  cursor: pointer;
}
.knopka:hover, .yazik button:hover { background: #e9dcc1; }
.knopka:active, .yazik button:active { box-shadow: inset 0 2px 0 #a18b68; }
.dni_nedeli, .setka_dney {
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  gap: 2px;
}
.dni_nedeli { border-bottom: 1px solid #c7b698; margin-bottom: 3px; }
.den_nedeli {
  padding: 8px 0;
  color: #654f3e;
  text-align: center;
  font: 700 clamp(.65rem, 2.8vw, .8rem)/1.1 system-ui, sans-serif;
}
.den_kalendarya {
  min-height: 44px;
  padding: 4px 0;
  color: #30281e;
  border: 0;
  border-bottom: 1px solid #d5c9ad;
  border-radius: 5px;
  background: transparent;
  font: 650 .9rem/1 system-ui, sans-serif;
  font-variant-numeric: tabular-nums;
  cursor: pointer;
}
.den_kalendarya:hover:not(:disabled) { background: #f0dfc1; }
.den_kalendarya.drugoy_mes { color: #766b5b; cursor: default; }
.den_kalendarya.segodnya { box-shadow: inset 0 0 0 2px #866245; }
.den_kalendarya.aktivniy, .den_kalendarya.aktivniy:hover, .yazik button.aktivniy {
  background: #714632;
  border-color: #714632;
  color: #fffaf1;
}
.kalendar button:focus-visible { outline: 2px solid #784327; outline-offset: -2px; }
.yazik { display: flex; justify-content: center; gap: 8px; margin-top: 14px; }
</style>
