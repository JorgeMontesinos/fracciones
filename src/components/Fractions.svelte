<script>
  let numerator = 1;
  let denominator = 2;

  function incrementNumerator() {
    if (numerator < denominator) numerator += 1;
  }

  function decrementNumerator() {
    if (numerator > 0) numerator -= 1;
  }

  function incrementDenominator() {
    if (denominator < 12) denominator += 1;
    if (numerator > denominator) numerator = denominator;
  }

  function decrementDenominator() {
    if (denominator > 1) denominator -= 1;
    if (numerator > denominator) numerator = denominator;
  }

  // Calculate SVG path for the filled slice
  $: angle = (numerator / denominator) * 360;
  $: largeArcFlag = angle > 180 ? 1 : 0;
  // Radius 50, center 50,50
  $: x = 50 + 50 * Math.sin((angle * Math.PI) / 180);
  $: y = 50 - 50 * Math.cos((angle * Math.PI) / 180);
  $: pathData =
    numerator === denominator
      ? "M 50 0 A 50 50 0 1 1 49.99 0 Z" // Full circle approximation
      : numerator === 0
      ? ""
      : `M 50 50 L 50 0 A 50 50 0 ${largeArcFlag} 1 ${x} ${y} Z`;

  // Generate lines for denominator
  $: lines = Array.from({ length: denominator }, (_, i) => {
    const a = (i * 360) / denominator;
    const x2 = 50 + 50 * Math.sin((a * Math.PI) / 180);
    const y2 = 50 - 50 * Math.cos((a * Math.PI) / 180);
    return { x1: 50, y1: 50, x2, y2 };
  });
</script>

<div class="fractions-container">
  <h2>Aprendiendo Fracciones</h2>

  <div class="controls">
    <div class="control-group">
      <label>Numerador (Partes pintadas): {numerator}</label>
      <div class="buttons">
        <button on:click={decrementNumerator} disabled={numerator === 0}>-</button>
        <button on:click={incrementNumerator} disabled={numerator === denominator}>+</button>
      </div>
    </div>
    
    <div class="fraction-display">
      <span class="num">{numerator}</span>
      <span class="bar"></span>
      <span class="den">{denominator}</span>
    </div>

    <div class="control-group">
      <label>Denominador (Total de partes): {denominator}</label>
      <div class="buttons">
        <button on:click={decrementDenominator} disabled={denominator === 1}>-</button>
        <button on:click={incrementDenominator} disabled={denominator === 12}>+</button>
      </div>
    </div>
  </div>

  <div class="visualization">
    <svg viewBox="0 0 100 100" width="300" height="300">
      <!-- Background Circle -->
      <circle cx="50" cy="50" r="50" fill="#eee" stroke="#333" stroke-width="1" />
      
      <!-- Filled Slice -->
      <path d={pathData} fill="#4CAF50" />
      
      <!-- Divider Lines -->
      {#each lines as line}
        <line x1={line.x1} y1={line.y1} x2={line.x2} y2={line.y2} stroke="#333" stroke-width="0.5" />
      {/each}
    </svg>
  </div>

  <p class="explanation">
    {#if numerator === 0}
      ¡No hay ninguna parte seleccionada!
    {:else if numerator === denominator}
      ¡Es un entero completo! (1)
    {:else}
      Has seleccionado <strong>{numerator}</strong> de <strong>{denominator}</strong> partes iguales.
    {/if}
  </p>
</div>

<style>
  .fractions-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    font-family: 'Comic Sans MS', 'Chalkboard SE', sans-serif; /* Kid-friendly font */
    padding: 20px;
    background-color: #f9f9f9;
    border-radius: 15px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    max-width: 600px;
    margin: 20px auto;
  }

  h2 {
    color: #333;
    margin-bottom: 20px;
  }

  .controls {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 30px;
  }

  .control-group {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .buttons button {
    width: 40px;
    height: 40px;
    font-size: 1.5rem;
    border: none;
    background-color: #2196F3;
    color: white;
    border-radius: 50%;
    cursor: pointer;
    margin: 0 5px;
    transition: transform 0.1s;
  }

  .buttons button:active {
    transform: scale(0.95);
  }

  .buttons button:disabled {
    background-color: #ccc;
    cursor: not-allowed;
  }

  .fraction-display {
    display: flex;
    flex-direction: column;
    align-items: center;
    font-size: 3rem;
    font-weight: bold;
    color: #333;
    margin: 0 20px;
  }

  .bar {
    width: 100%;
    height: 4px;
    background-color: #333;
    margin: 5px 0;
  }

  .visualization {
    margin-bottom: 20px;
  }

  .explanation {
    font-size: 1.2rem;
    text-align: center;
    color: #555;
  }
</style>
