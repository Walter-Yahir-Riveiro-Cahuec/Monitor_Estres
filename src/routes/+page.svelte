<script>
  import { text } from "@sveltejs/kit";

  // FASE 1: LA MEMORIA (EL CEREBRO REACTIVO)
  // $state() crea variables reactivas. Si estas cambian, el HTML se actualiza solo.
    let stressLevel = $state(1);
    let descriptionDecision = $state("");

    // JSDoc: El "Contrato". Le decimos al editor estrictamente qué forma tienen los datos de la lista.
  // Esto evita que metamos propiedades equivocadas y nos protege de "pantallas blancas".
    // Le decimos al editor exactamente qué forma tiene el objeto que guardaremos
  /** @type {Array<{text: string, stress: number}>} */
    let decisionHistory = $state([]);

    // $derived() vigila a nivelEstres. Si el estrés cambia, esta variable recalcula su texto al instante.
  // Evitamos crear otro $state manual porque se deduce de un dato que ya existe (Cero redundancia).
    let centralState = $derived(
        stressLevel >= 8 
        ? "Alertar: Secuestro de la amigdala. Sistema primitivo al mando. !bloqueo de la corteza prefrontal!, No tome decisiones importantes. Es importante tratar de reducir el estrés y encontrar formas de calmarse para poder recuperar el control de la situación."
        : "Cortex prefrontal al mando. Toma de decisiones racionales y control emocional. Mantén el estrés bajo control para seguir funcionando de manera óptima."
    );

    // FASE 2: LA LÓGICA DE NEGOCIO (ACCIONES)
    // 1. Cláusula de Guarda: Si el estrés es crítico, mostramos alerta y MATAMOS la función con 'return'.
    const executeDecision = () => {
        if (stressLevel >= 8) {
            alert("⚠️ Advertencia: Su estrés está por encima de lo normal. Tómelo con calma. Acción bloqueada por la amígdala.");
            return;
        }
        // 2. Segunda Cláusula: Validamos que el usuario no intente guardar una decisión vacía.
        if (descriptionDecision === "") {
            alert("Por favor, describa la decisión que está a punto de tomar.");
            return;
        }
        // 3. Empaquetamos los datos en un Objeto respetando estrictamente el contrato de arriba.
        const newDecision = {
            text: descriptionDecision,
            stress: stressLevel
        };
        // 4. Inyectamos el objeto al final de nuestra lista reactiva.
        decisionHistory.push(newDecision);
        // 5. UX: Limpiamos la caja de texto para el siguiente uso.
        descriptionDecision = "";
    };
</script>

<main class="main-h-screen bg-gray-100 p-8 flex flex-col items-center">
    <div class="bg-white p-6 rounded-xl shadow-lg w-full max-w-md">
        <h1 class="text-2xl font-bold text-center mb-6">Monitor de Nivel de Estrés</h1>
        <label for="input_decision" class="block mb-2 font-semibold text-gray-700">¿Qué decisión estás a punto de tomar?</label>
        <input 
        id="input_decision"
        type="text"
        bind:value={descriptionDecision}
        placeholder="Ej. Mandar una mensaje enojado..."
        class="w-full p-2 border rounded mb-6"
        />
    </div>

    <label for="current_stress" class="block mb-2 font-semibold text-gray-700">Nivel de estres actual: <span class="text-blue-600 text-xl font-bold">{stressLevel}</span>/10</label>
    <input 
    id="current_stress"
    type="text"
    min="1"
    max="10"
    bind:value={stressLevel}
    class="w-40 mb-4 border rounded-2xl cursor-pointer text-center"
    >

    <div class={`p-4 mb-6 rounded border ${stressLevel >= 8 ? 'bg-red-100 border-red-300 text-red-800' : 'bg-green-100 border-green-300 text-green-800'}`}>
        <p class="font-medium text-center">{centralState}</p>
    </div>

    <button 
    disabled={stressLevel >= 8}
    onclick={executeDecision}
    class="w-50 bg-slate-800 hover:bg-slate-900 text-white font-bold py-3 px-4 rounded transition-colors">Tomar Decision
    </button>

    <div class="w-full max-w-md mt-8">
        <h2 class="text-xl font-bold text-gray-800 mb-4 border-b pb-2">Libreta de Apuntes</h2>

        {#if decisionHistory.length === 0}
            <p class="text-gray-500 italic text-center bg-gray-50 p-4 rounder border">Aun no hay decisiones registradas por hoy.</p>
            {:else}
            <ul class="space-y-3">
                {#each decisionHistory as item}
                    <li class="bg-white p-4 rounded-lg shadow-sm border-l-4 {item.stress >=5 ? 'border-yellow-500' : 'border-green-500'} flex justify-between items-center">
                        <div>
                            <p class="font-semibold text-gray-800">{item.text}</p>
                            <p class="text-xs text-gray-500">Estres Registrado: {item.stress}</p>
                        </div>
                    </li>
                {/each}
            </ul>
        {/if}
    </div>
</main>