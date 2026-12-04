<script>
  // Exportamos la variable numero para poder llamarla desde App.svelte
  export let numero;
  let resultado; // variable local

  // $: genera reactividad: se recalcula cada vez que cambia "numero"
  $: {
    const n = Number(numero);
    if (numero === '' || numero === null || Number.isNaN(n)) resultado = 'no válido';
    else if (n === 0) resultado = 'neutro';
    else if (n % 2 === 0) resultado = 'par';
    else resultado = 'impar';
  }
</script>

<!-- Las variables las llamamos entre llaves -->
<p>El número {numero} es {resultado}</p>

<style>
  p {
    color: rgb(34, 5, 112);
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    font-size: 25px;
  }
</style>
