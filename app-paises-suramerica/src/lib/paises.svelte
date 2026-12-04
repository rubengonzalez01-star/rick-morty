<script>
  export let pais;
  /* [0]=Nombre [1]=capital [2]=población [3]=moneda [4]=área [5]=código de bandera */
  const paises = {
    argentina: ["Argentina", "Buenos Aires", "46,2 millones", "Peso argentino", "2,78 millones km²", "ar"],
    bolivia: ["Bolivia", "Sucre (sede de gobierno: La Paz)", "12,2 millones", "Boliviano", "1,098 millones km²", "bo"],
    brasil: ["Brasil", "Brasilia", "214,3 millones", "Real brasileño", "8,51 millones km²", "br"],
    chile: ["Chile", "Santiago", "19,5 millones", "Peso chileno", "756.102 km²", "cl"],
    colombia: ["Colombia", "Bogotá", "51,52 millones", "Peso colombiano", "1,142 millones km²", "co"],
    ecuador: ["Ecuador", "Quito", "17,8 millones", "Dólar estadounidense", "256.370 km²", "ec"],
    guyana: ["Guyana", "Georgetown", "0,8 millones", "Dólar guyanés", "214.969 km²", "gy"],
    paraguay: ["Paraguay", "Asunción", "6,8 millones", "Guaraní", "406.752 km²", "py"],
    peru: ["Perú", "Lima", "33,72 millones", "Sol peruano", "1.285.216 km²", "pe"],
    surinam: ["Surinam", "Paramaribo", "0,6 millones", "Dólar surinamés", "163.820 km²", "sr"],
    uruguay: ["Uruguay", "Montevideo", "3,4 millones", "Peso uruguayo", "176.215 km²", "uy"],
    venezuela: ["Venezuela", "Caracas", "28,2 millones", "Bolívar", "916.445 km²", "ve"],
  };
  $: p = paises[pais];
</script>

{#if p}
<div class="main">
  <div class="col1">
    <img src="https://flagcdn.com/w320/{p[5]}.png" alt="Bandera de {p[0]}" width="300" />
  </div>
  <div class="col2">
    <div class="linea"><strong>País:</strong> {p[0]}</div>
    <div class="linea"><strong>Capital:</strong> {p[1]}</div>
    <div class="linea"><strong>Población:</strong> {p[2]}</div>
    <div class="linea"><strong>Moneda:</strong> {p[3]}</div>
    <div class="linea"><strong>Extensión:</strong> {p[4]}</div>
  </div>
</div>
{/if}

<style>
  .main {
    display: grid;
    grid-template-columns: 320px 1fr;
    grid-gap: 5px;
    border-radius: 10px;
    border: 2px solid rgb(186, 190, 182);
    box-shadow: 5px 5px 5px black;
    margin: 0 5px 10px 0;
  }
  .col1 { grid-column: 1; margin: 5px; padding: 5px; }
  .col1 img { max-width: 100%; height: auto; }
  .col2 { grid-column: 2; margin: 5px; padding: 5px; }
  strong { color: blue; font-weight: bolder; }
  .linea { font-size: 20px; margin-bottom: 18px; }
</style>
