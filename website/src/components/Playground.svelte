<script lang="ts">
  import { onMount } from 'svelte';
  import { rut, money, geo, telecom, date } from '@urzuaf/clutils';

  type TabId = 'rut' | 'money' | 'geo' | 'telecom' | 'date';

  const tabs: { id: TabId; num: string; label: string; importPath: string }[] = [
    { id: 'rut', num: '01', label: 'RUT', importPath: "import { rut } from '@urzuaf/clutils'" },
    { id: 'money', num: '02', label: 'Dinero', importPath: "import { money } from '@urzuaf/clutils'" },
    { id: 'geo', num: '03', label: 'Geografía', importPath: "import { geo } from '@urzuaf/clutils'" },
    { id: 'telecom', num: '04', label: 'Teléfono', importPath: "import { telecom } from '@urzuaf/clutils'" },
    { id: 'date', num: '05', label: 'Fecha', importPath: "import { date } from '@urzuaf/clutils'" },
  ];

  let activeTab = $state<TabId>('rut');
  const currentTab = $derived(tabs.find((t) => t.id === activeTab) ?? tabs[0]);

  // ── 01. RUT ──────────────────────────────────────────────────────────────────
  let rutInput = $state('18.123.458-k');
  const rutError = $derived(rut.validateDetailed(rutInput));
  const rutValid = $derived(rutError === null);
  const rutFormatted = $derived(rut.format(rutInput));
  const rutCleaned = $derived(rut.clean(rutInput));
  const rutMasked = $derived(rut.mask(rutInput));
  const rutParts = $derived.by(() => {
    try {
      return rut.split(rutInput);
    } catch {
      return null;
    }
  });

  // ── 02. Dinero ───────────────────────────────────────────────────────────────
  let amountInput = $state('100000');
  let amountIsBruto = $state(false);
  const numericAmount = $derived.by(() => {
    const cleaned = amountInput.replace(/[^\d-]/g, '');
    const parsed = Number.parseInt(cleaned, 10);
    return Number.isFinite(parsed) ? Math.min(Math.abs(parsed), 999_999_999) : 0;
  });
  const iva = $derived(money.calculateIVA(numericAmount, amountIsBruto));
  const amountWords = $derived.by(() => {
    try {
      return money.toWords(iva.bruto);
    } catch {
      return '—';
    }
  });

  // ── 03. Geografía ────────────────────────────────────────────────────────────
  let geoQuery = $state('nunoa');
  let selectedCut = $state('13120');

  const geoMatches = $derived(geo.searchComunas(geoQuery).slice(0, 6));
  const activeComuna = $derived.by(() => {
    const exactFromMatches = geoMatches.find((c) => c.cut === selectedCut);
    if (exactFromMatches) return exactFromMatches;
    if (geoMatches.length > 0) return geoMatches[0];
    return geo.findComuna(selectedCut);
  });
  const activeProvincia = $derived(activeComuna ? geo.getProvinciaByComuna(activeComuna.cut) : null);
  const activeRegion = $derived(activeComuna ? geo.getRegionByComuna(activeComuna.cut) : null);

  function selectGeoPreset(q: string) {
    geoQuery = q;
    const first = geo.searchComunas(q)[0];
    if (first) selectedCut = first.cut;
  }

  // ── 04. Teléfono ─────────────────────────────────────────────────────────────
  let phoneInput = $state('+56 9 8765 4321');
  const phoneValid = $derived(telecom.validatePhone(phoneInput));
  const phoneType = $derived(telecom.getPhoneType(phoneInput));
  const phoneIntl = $derived.by(() => {
    try {
      return telecom.formatPhone(phoneInput, 'international');
    } catch {
      return '—';
    }
  });
  const phoneNat = $derived.by(() => {
    try {
      return telecom.formatPhone(phoneInput, 'national');
    } catch {
      return '—';
    }
  });
  const phoneE164 = $derived.by(() => {
    try {
      return telecom.formatPhone(phoneInput, 'e164');
    } catch {
      return '—';
    }
  });

  const phoneTypeLabels: Record<string, string> = {
    mobile: 'Móvil',
    landline: 'Red fija',
    voip: 'VoIP (44)',
    toll_free: 'Línea 800',
    shared_cost: 'Línea 600',
    emergency: 'Emergencia',
    unknown: 'Desconocido',
  };

  // ── 05. Fecha ────────────────────────────────────────────────────────────────
  let dateInput = $state('18/09/2026');
  const parsedDate = $derived.by(() => {
    try {
      const d = date.parseDate(dateInput);
      return {
        ok: true as const,
        full: date.formatDate(d, 'full'),
        formal: date.formatDate(d, 'formal'),
        hyphen: date.formatDate(d, 'numeric_hyphen'),
        weekend: date.isWeekend(d),
      };
    } catch (err) {
      return {
        ok: false as const,
        message: err instanceof Error ? err.message : 'Fecha inválida',
      };
    }
  });

  let clocks = $state<{ santiago: string; magallanes: string; easter: string } | null>(null);

  function formatClock(d: Date): string {
    const hh = String(d.getHours()).padStart(2, '0');
    const mm = String(d.getMinutes()).padStart(2, '0');
    const ss = String(d.getSeconds()).padStart(2, '0');
    return `${hh}:${mm}:${ss}`;
  }

  onMount(() => {
    const update = () => {
      clocks = {
        santiago: formatClock(date.nowChile()),
        magallanes: formatClock(date.nowMagallanes()),
        easter: formatClock(date.nowEasterIsland()),
      };
    };
    update();
    const id = setInterval(update, 1000);
    return () => clearInterval(id);
  });
</script>

<div class="brutal-box">
  <!-- Header + Tabs -->
  <div class="border-b border-[#D4D4D8] p-4 sm:p-6 dark:border-[#27272E]">
    <div class="flex flex-col gap-2 sm:flex-row sm:items-end sm:justify-between">
      <div>
        <span class="font-mono text-xs font-bold tracking-wider text-[#C81E2E] uppercase dark:text-[#F87171]">
          01 / Playground en vivo
        </span>
        <h2 class="mt-1 text-2xl font-black tracking-tight sm:text-3xl">
          Explora cada módulo
        </h2>
      </div>
      <code class="w-fit border border-[#D4D4D8] bg-[#F7F7F5] px-2.5 py-1 font-mono text-[11px] text-neutral-700 dark:border-[#2E2E35] dark:bg-[#0B0B0C] dark:text-neutral-300">
        {currentTab.importPath}
      </code>
    </div>

    <!-- Barra de tabs -->
    <div
      class="mt-5 flex gap-2 overflow-x-auto pb-1"
      role="tablist"
      aria-label="Módulos de clutils"
    >
      {#each tabs as tab}
        <button
          type="button"
          role="tab"
          aria-selected={activeTab === tab.id}
          onclick={() => (activeTab = tab.id)}
          class={[
            'shrink-0 cursor-pointer border-[1.5px] px-3.5 py-2 font-mono text-xs font-bold transition-colors',
            activeTab === tab.id
              ? 'border-[#C81E2E] bg-[#C81E2E] text-white dark:border-[#E5484D] dark:bg-[#E5484D] dark:text-[#0B0B0C]'
              : 'border-[#C8C8CE] bg-[#F7F7F5] text-[#111111] hover:border-[#27272A] hover:bg-neutral-200/70 dark:border-[#2E2E35] dark:bg-[#0B0B0C] dark:text-[#F3F3F1] dark:hover:border-[#52525B] dark:hover:bg-[#1C1C20]',
          ].join(' ')}
        >
          <span class="mr-1.5 opacity-70">{tab.num}</span>{tab.label}
        </button>
      {/each}
    </div>
  </div>

  <!-- Contenido del tab activo -->
  <div class="p-4 sm:p-6 lg:p-8">
    {#if activeTab === 'rut'}
      <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
        <!-- Entrada RUT -->
        <div class="flex flex-col gap-4 border border-[#D4D4D8] bg-[#F7F7F5] p-4 lg:col-span-5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
          <div>
            <label for="pg-rut" class="mb-2 block font-mono text-xs font-bold uppercase">
              Ingresa un RUT / RUN
            </label>
            <input
              id="pg-rut"
              type="text"
              bind:value={rutInput}
              placeholder="Ej: 18.123.458-k"
              autocomplete="off"
              class="brutal-input font-mono text-base"
            />
          </div>

          <div class="flex flex-wrap gap-2">
            <button
              type="button"
              onclick={() => (rutInput = rut.generatePerson())}
              class="cursor-pointer border border-[#C8C8CE] bg-white px-3 py-1.5 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
            >
              Generar persona
            </button>
            <button
              type="button"
              onclick={() => (rutInput = rut.generateBusiness())}
              class="cursor-pointer border border-[#C8C8CE] bg-white px-3 py-1.5 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
            >
              Generar empresa
            </button>
            <button
              type="button"
              onclick={() => (rutInput = '18.123.458-9')}
              class="cursor-pointer border border-[#C8C8CE] bg-white px-3 py-1.5 font-mono text-xs font-semibold hover:border-[#C81E2E] hover:text-[#C81E2E] dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F87171] dark:hover:text-[#F87171]"
            >
              Probar inválido
            </button>
          </div>

          <p class="text-xs leading-relaxed text-neutral-600 dark:text-neutral-400">
            Validación estricta con algoritmo Módulo 11, rechazo de formatos mal formados y ofuscación compatible con la Ley 19.628.
          </p>
        </div>

        <!-- Resultados RUT -->
        <div class="flex flex-col gap-2.5 lg:col-span-7">
          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-[#F7F7F5] px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
            <div>
              <span class="block text-xs font-bold">Validación detallada</span>
              <code class="font-mono text-[11px] text-neutral-500">rut.validateDetailed(input)</code>
            </div>
            {#if rutValid}
              <span class="bg-emerald-700 px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-emerald-500 dark:text-[#0B0B0C]">
                VÁLIDO <span class="font-normal opacity-80">(null)</span>
              </span>
            {:else}
              <span class="bg-[#C81E2E] px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-[#E5484D] dark:text-[#0B0B0C]">
                ERR #{rutError?.code} · {rutError?.message}
              </span>
            {/if}
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formateo estándar</span>
              <code class="font-mono text-[11px] text-neutral-500">rut.format(input)</code>
            </div>
            <strong class="font-mono text-sm">{rutFormatted || '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Limpieza y normalización</span>
              <code class="font-mono text-[11px] text-neutral-500">rut.clean(input)</code>
            </div>
            <strong class="font-mono text-sm">{rutCleaned || '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Ofuscación (Ley 19.628)</span>
              <code class="font-mono text-[11px] text-neutral-500">rut.mask(input)</code>
            </div>
            <strong class="font-mono text-sm">{rutMasked || '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Separar cuerpo y DV</span>
              <code class="font-mono text-[11px] text-neutral-500">rut.split(input)</code>
            </div>
            <strong class="font-mono text-sm">
              {rutParts ? `{ body: "${rutParts.body}", dv: "${rutParts.dv}" }` : '—'}
            </strong>
          </div>
        </div>
      </div>

    {:else if activeTab === 'money'}
      <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
        <!-- Entrada Dinero -->
        <div class="flex flex-col gap-4 border border-[#D4D4D8] bg-[#F7F7F5] p-4 lg:col-span-5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
          <div>
            <div class="mb-2 flex items-center justify-between gap-2">
              <label for="pg-money" class="font-mono text-xs font-bold uppercase">
                Monto en pesos (CLP)
              </label>
              <button
                type="button"
                onclick={() => (amountIsBruto = !amountIsBruto)}
                class="cursor-pointer border border-[#C8C8CE] bg-white px-2.5 py-0.5 font-mono text-[11px] font-bold hover:border-[#C81E2E] hover:text-[#C81E2E] dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F87171] dark:hover:text-[#F87171]"
              >
                Modo: {amountIsBruto ? 'Bruto (con IVA)' : 'Neto (sin IVA)'}
              </button>
            </div>
            <input
              id="pg-money"
              type="text"
              inputmode="numeric"
              bind:value={amountInput}
              placeholder="Ej: 100000"
              class="brutal-input font-mono text-base"
            />
          </div>

          <div class="flex flex-wrap gap-2">
            {#each ['15990', '100000', '1250000'] as preset}
              <button
                type="button"
                onclick={() => (amountInput = preset)}
                class="cursor-pointer border border-[#C8C8CE] bg-white px-3 py-1.5 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
              >
                {money.formatCLP(Number(preset))}
              </button>
            {/each}
          </div>

          <p class="text-xs leading-relaxed text-neutral-600 dark:text-neutral-400">
            Cuadratura contable del SII (<code class="font-mono">Neto + IVA === Bruto</code>) sin descuadres de punto flotante, más conversión a palabras formales en español chileno.
          </p>
        </div>

        <!-- Resultados Dinero -->
        <div class="flex flex-col gap-3 lg:col-span-7">
          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formato en pesos chilenos</span>
              <code class="font-mono text-[11px] text-neutral-500">money.formatCLP({numericAmount})</code>
            </div>
            <strong class="font-mono text-sm">{money.formatCLP(numericAmount)}</strong>
          </div>

          <div class="border border-[#D4D4D8] bg-[#F7F7F5] p-3.5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
            <div>
              <span class="block text-xs font-bold">Desglose de IVA 19% (regla SII)</span>
              <code class="font-mono text-[11px] text-neutral-500">
                money.calculateIVA({numericAmount}, {String(amountIsBruto)})
              </code>
            </div>
            <div class="mt-3 grid grid-cols-3 gap-3 font-mono">
              <div class="border border-[#D4D4D8] bg-white p-2.5 dark:border-[#26262C] dark:bg-[#141416]">
                <span class="block text-[10px] text-neutral-500">NETO</span>
                <strong class="text-sm sm:text-base">{money.formatCLP(iva.neto)}</strong>
              </div>
              <div class="border border-[#D4D4D8] bg-white p-2.5 dark:border-[#26262C] dark:bg-[#141416]">
                <span class="block text-[10px] text-neutral-500">IVA (19%)</span>
                <strong class="text-sm sm:text-base">{money.formatCLP(iva.iva)}</strong>
              </div>
              <div class="border border-[#C81E2E]/40 bg-white p-2.5 dark:border-[#E5484D]/40 dark:bg-[#141416]">
                <span class="block text-[10px] text-neutral-500">BRUTO</span>
                <strong class="text-sm text-[#C81E2E] sm:text-base dark:text-[#F87171]">
                  {money.formatCLP(iva.bruto)}
                </strong>
              </div>
            </div>
          </div>

          <div class="border border-[#D4D4D8] bg-white p-3.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <span class="block text-xs font-bold">Monto escrito en palabras</span>
            <code class="font-mono text-[11px] text-neutral-500">money.toWords({iva.bruto})</code>
            <p class="mt-1.5 text-sm font-semibold italic">“{amountWords}”</p>
          </div>
        </div>
      </div>

    {:else if activeTab === 'geo'}
      <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
        <!-- Entrada Geo -->
        <div class="flex flex-col gap-4 border border-[#D4D4D8] bg-[#F7F7F5] p-4 lg:col-span-5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
          <div>
            <label for="pg-geo" class="mb-2 block font-mono text-xs font-bold uppercase">
              Busca una comuna (nombre o CUT)
            </label>
            <input
              id="pg-geo"
              type="text"
              bind:value={geoQuery}
              placeholder="Ej: nunoa, viña, 13120, temuco..."
              autocomplete="off"
              class="brutal-input font-mono text-base"
            />
          </div>

          <div class="flex flex-wrap gap-2">
            {#each ['Ñuñoa', 'Viña del Mar', 'Concepción', 'Punta Arenas'] as preset}
              <button
                type="button"
                onclick={() => selectGeoPreset(preset)}
                class="cursor-pointer border border-[#C8C8CE] bg-white px-2.5 py-1 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
              >
                {preset}
              </button>
            {/each}
          </div>

          <!-- Lista de resultados del autocompletado -->
          <div class="border border-[#D4D4D8] bg-white p-2.5 dark:border-[#26262C] dark:bg-[#141416]">
            <div class="mb-2 flex items-center justify-between gap-2">
              <div>
                <span class="block text-[11px] font-bold">Coincidencias ({geoMatches.length})</span>
                <code class="font-mono text-[10px] text-neutral-500">geo.searchComunas("{geoQuery}")</code>
              </div>
            </div>
            {#if geoMatches.length > 0}
              <div class="flex flex-wrap gap-1.5">
                {#each geoMatches as c}
                  <button
                    type="button"
                    onclick={() => (selectedCut = c.cut)}
                    class={[
                      'cursor-pointer border px-2.5 py-1 text-xs font-semibold transition-colors',
                      activeComuna?.cut === c.cut
                        ? 'border-[#1D4ED8] bg-[#1D4ED8] text-white dark:border-[#3B82F6] dark:bg-[#3B82F6] dark:text-[#0B0B0C]'
                        : 'border-[#D4D4D8] bg-[#F7F7F5] hover:border-[#111111] dark:border-[#2E2E35] dark:bg-[#0B0B0C] dark:hover:border-[#E5E5E2]',
                    ].join(' ')}
                  >
                    {c.name} <span class="font-mono text-[10px] opacity-75">({c.cut})</span>
                  </button>
                {/each}
              </div>
            {:else}
              <p class="font-mono text-xs text-neutral-500">Sin coincidencias en las 346 comunas.</p>
            {/if}
          </div>
        </div>

        <!-- Resultados Geo -->
        <div class="flex flex-col gap-2.5 lg:col-span-7">
          {#if activeComuna}
            <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-3 dark:border-[#26262C] dark:bg-[#19191D]">
              <div>
                <span class="block text-xs font-bold">Comuna y código CUT</span>
                <code class="font-mono text-[11px] text-neutral-500">geo.findComuna("{activeComuna.cut}")</code>
              </div>
              <strong class="text-sm font-bold">
                {activeComuna.name} <span class="font-mono text-xs text-neutral-500">CUT {activeComuna.cut}</span>
              </strong>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-3 dark:border-[#26262C] dark:bg-[#19191D]">
              <div>
                <span class="block text-xs font-bold">Provincia</span>
                <code class="font-mono text-[11px] text-neutral-500">geo.getProvinciaByComuna("{activeComuna.cut}")</code>
              </div>
              <strong class="text-sm font-bold">
                {activeProvincia?.name} <span class="font-mono text-xs text-neutral-500">#{activeProvincia?.code}</span>
              </strong>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-3 dark:border-[#26262C] dark:bg-[#19191D]">
              <div>
                <span class="block text-xs font-bold">Región oficial</span>
                <code class="font-mono text-[11px] text-neutral-500">geo.getRegionByComuna("{activeComuna.cut}")</code>
              </div>
              <strong class="text-sm font-bold">
                {activeRegion?.name}
                <span class="ml-1 font-mono text-xs text-[#1D4ED8] dark:text-[#60A5FA]">
                  {activeRegion?.isoCode}
                </span>
              </strong>
            </div>

            <p class="pt-1 font-mono text-[11px] text-neutral-500">
              Catálogo DPA oficial embebido: 16 regiones · 56 provincias · 346 comunas (tolerante a tildes, mayúsculas y eñes).
            </p>
          {/if}
        </div>
      </div>

    {:else if activeTab === 'telecom'}
      <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
        <!-- Entrada Teléfono -->
        <div class="flex flex-col gap-4 border border-[#D4D4D8] bg-[#F7F7F5] p-4 lg:col-span-5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
          <div>
            <label for="pg-phone" class="mb-2 block font-mono text-xs font-bold uppercase">
              Número telefónico chileno
            </label>
            <input
              id="pg-phone"
              type="text"
              bind:value={phoneInput}
              placeholder="Ej: +56 9 8765 4321"
              autocomplete="off"
              class="brutal-input font-mono text-base"
            />
          </div>

          <div class="flex flex-wrap gap-2">
            {#each [
              { label: 'Móvil', val: '987654321' },
              { label: 'Fijo Stgo', val: '223456789' },
              { label: 'Fijo Valpo', val: '+56 32 245 6789' },
              { label: 'Línea 800', val: '800 123 456' },
              { label: '133', val: '133' },
            ] as preset}
              <button
                type="button"
                onclick={() => (phoneInput = preset.val)}
                class="cursor-pointer border border-[#C8C8CE] bg-white px-2.5 py-1 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
              >
                {preset.label}
              </button>
            {/each}
          </div>

          <p class="text-xs leading-relaxed text-neutral-600 dark:text-neutral-400">
            Validación y clasificación oficial según norma SUBTEL (móviles, red fija regional, VoIP 44, líneas 800/600 y emergencias).
          </p>
        </div>

        <!-- Resultados Teléfono -->
        <div class="flex flex-col gap-2.5 lg:col-span-7">
          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-[#F7F7F5] px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
            <div>
              <span class="block text-xs font-bold">Validación SUBTEL</span>
              <code class="font-mono text-[11px] text-neutral-500">telecom.validatePhone(input)</code>
            </div>
            {#if phoneValid}
              <span class="bg-emerald-700 px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-emerald-500 dark:text-[#0B0B0C]">
                true
              </span>
            {:else}
              <span class="bg-[#C81E2E] px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-[#E5484D] dark:text-[#0B0B0C]">
                false
              </span>
            {/if}
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Tipo de red</span>
              <code class="font-mono text-[11px] text-neutral-500">telecom.getPhoneType(input)</code>
            </div>
            <strong class="font-mono text-sm">
              "{phoneType}" <span class="text-xs font-normal text-neutral-500">({phoneTypeLabels[phoneType] ?? phoneType})</span>
            </strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formato internacional</span>
              <code class="font-mono text-[11px] text-neutral-500">telecom.formatPhone(input, 'international')</code>
            </div>
            <strong class="font-mono text-sm">{phoneIntl}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formato nacional</span>
              <code class="font-mono text-[11px] text-neutral-500">telecom.formatPhone(input, 'national')</code>
            </div>
            <strong class="font-mono text-sm">{phoneNat}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Estándar E.164</span>
              <code class="font-mono text-[11px] text-neutral-500">telecom.formatPhone(input, 'e164')</code>
            </div>
            <strong class="font-mono text-sm">{phoneE164}</strong>
          </div>
        </div>
      </div>

    {:else if activeTab === 'date'}
      <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
        <!-- Entrada Fecha -->
        <div class="flex flex-col gap-4 border border-[#D4D4D8] bg-[#F7F7F5] p-4 lg:col-span-5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
          <div>
            <label for="pg-date" class="mb-2 block font-mono text-xs font-bold uppercase">
              Fecha en formato chileno (DD/MM/YYYY)
            </label>
            <input
              id="pg-date"
              type="text"
              bind:value={dateInput}
              placeholder="18/09/2026"
              autocomplete="off"
              class="brutal-input font-mono text-base"
            />
          </div>

          <div class="flex flex-wrap gap-2">
            {#each [
              { label: '18/09/2026', val: '18/09/2026' },
              { label: 'Bisiesto (29/02/2024)', val: '29/02/2024' },
              { label: 'Inválida (31/02/2026)', val: '31/02/2026' },
            ] as preset}
              <button
                type="button"
                onclick={() => (dateInput = preset.val)}
                class="cursor-pointer border border-[#C8C8CE] bg-white px-2.5 py-1 font-mono text-xs font-semibold hover:border-[#111111] hover:bg-[#111111] hover:text-white dark:border-[#32323A] dark:bg-[#141416] dark:hover:border-[#F3F3F1] dark:hover:bg-[#F3F3F1] dark:hover:text-[#0B0B0C]"
              >
                {preset.label}
              </button>
            {/each}
          </div>

          <!-- Husos horarios en vivo -->
          <div class="border border-[#D4D4D8] bg-white p-3 dark:border-[#26262C] dark:bg-[#141416]">
            <span class="block text-[11px] font-bold">
              Hora actual en los 3 husos de Chile
            </span>
            <div class="mt-2 grid grid-cols-3 gap-2 font-mono text-xs">
              <div>
                <span class="block text-[10px] font-sans font-semibold text-neutral-600 dark:text-neutral-400">Santiago</span>
                <span class="block text-[10px] text-neutral-500">nowChile()</span>
                <strong class="mt-0.5 block">{clocks ? clocks.santiago : '--:--:--'}</strong>
              </div>
              <div>
                <span class="block text-[10px] font-sans font-semibold text-neutral-600 dark:text-neutral-400">Magallanes</span>
                <span class="block text-[10px] text-neutral-500">nowMagallanes()</span>
                <strong class="mt-0.5 block">{clocks ? clocks.magallanes : '--:--:--'}</strong>
              </div>
              <div>
                <span class="block text-[10px] font-sans font-semibold text-neutral-600 dark:text-neutral-400">Rapa Nui</span>
                <span class="block text-[10px] text-neutral-500">nowEasterIsland()</span>
                <strong class="mt-0.5 block">{clocks ? clocks.easter : '--:--:--'}</strong>
              </div>
            </div>
          </div>
        </div>

        <!-- Resultados Fecha -->
        <div class="flex flex-col gap-2.5 lg:col-span-7">
          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-[#F7F7F5] px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#0B0B0C]">
            <div>
              <span class="block text-xs font-bold">Parseo estricto DD/MM/YYYY</span>
              <code class="font-mono text-[11px] text-neutral-500">date.parseDate(input)</code>
            </div>
            {#if parsedDate.ok}
              <span class="bg-emerald-700 px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-emerald-500 dark:text-[#0B0B0C]">
                VÁLIDA
              </span>
            {:else}
              <span class="bg-[#C81E2E] px-2 py-0.5 font-mono text-xs font-bold text-white dark:bg-[#E5484D] dark:text-[#0B0B0C]">
                {parsedDate.message}
              </span>
            {/if}
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Fecha completa en español</span>
              <code class="font-mono text-[11px] text-neutral-500">date.formatDate(d, 'full')</code>
            </div>
            <strong class="text-sm">{parsedDate.ok ? parsedDate.full : '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formato formal</span>
              <code class="font-mono text-[11px] text-neutral-500">date.formatDate(d, 'formal')</code>
            </div>
            <strong class="text-sm">{parsedDate.ok ? parsedDate.formal : '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Formato numérico con guiones</span>
              <code class="font-mono text-[11px] text-neutral-500">date.formatDate(d, 'numeric_hyphen')</code>
            </div>
            <strong class="font-mono text-sm">{parsedDate.ok ? parsedDate.hyphen : '—'}</strong>
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 border border-[#D4D4D8] bg-white px-3.5 py-2.5 dark:border-[#26262C] dark:bg-[#19191D]">
            <div>
              <span class="block text-xs font-bold">Detección de fin de semana</span>
              <code class="font-mono text-[11px] text-neutral-500">date.isWeekend(d)</code>
            </div>
            <strong class="font-mono text-sm">
              {parsedDate.ok ? `${parsedDate.weekend} (${parsedDate.weekend ? 'fin de semana' : 'día de semana'})` : '—'}
            </strong>
          </div>
        </div>
      </div>
    {/if}
  </div>
</div>
