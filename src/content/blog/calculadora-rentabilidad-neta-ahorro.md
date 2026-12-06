---
title: "Calculadora de Rentabilidad Neta del Ahorro en España (2026-2027): cuánto te queda tras el IRPF"
description: "Calcula cuánto ganas realmente en tu cuenta remunerada, depósito o inversión después de aplicar los tramos del IRPF del ahorro (19% al 30%) y la retención de Hacienda."
pubDate: 2026-12-06
---

Introduce el capital, la rentabilidad bruta (% TAE) y el plazo en meses para saber cuánto dinero limpio te queda en el bolsillo después de aplicar los impuestos vigentes en España.

<div id="calc-rentabilidad-neta" style="max-width: 680px; margin: 24px auto; padding: 24px; border: 1px solid #e2e8f0; border-radius: 12px; background: #ffffff; font-family: system-ui, -apple-system, sans-serif; box-shadow: 0 4px 12px rgba(0,0,0,0.04);">
  <h2 style="margin-top: 0; font-size: 1.35rem; color: #0f172a;">Simulador de Rentabilidad Neta tras IRPF</h2>
  <p style="color: #475569; font-size: 0.95rem; margin-bottom: 20px;">Calcula los intereses reales que te quedan en el bolsillo después de impuestos en España.</p>

  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 20px;">
    <div>
      <label for="capital-inicial" style="display: block; font-weight: 600; font-size: 0.9rem; color: #1e293b; margin-bottom: 6px;">Capital invertido (€)</label>
      <input type="number" id="capital-inicial" value="10000" min="100" step="100" style="width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 1rem; box-sizing: border-box;">
    </div>

    <div>
      <label for="tae-bruta" style="display: block; font-weight: 600; font-size: 0.9rem; color: #1e293b; margin-bottom: 6px;">Rentabilidad bruta (% TAE)</label>
      <input type="number" id="tae-bruta" value="3.20" min="0.1" max="50" step="0.05" style="width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 1rem; box-sizing: border-box;">
    </div>

    <div>
      <label for="plazo-meses" style="display: block; font-weight: 600; font-size: 0.9rem; color: #1e293b; margin-bottom: 6px;">Plazo (meses)</label>
      <input type="number" id="plazo-meses" value="12" min="1" max="120" step="1" style="width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 1rem; box-sizing: border-box;">
    </div>
  </div>

  <div style="background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 10px; padding: 18px; display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 14px; text-align: center;">
    <div>
      <span style="display: block; font-size: 0.8rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.03em;">Interés bruto</span>
      <strong id="res-bruto" style="font-size: 1.25rem; color: #0f172a;">320,00 €</strong>
    </div>
    <div>
      <span style="display: block; font-size: 0.8rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.03em;">Impuestos IRPF</span>
      <strong id="res-impuestos" style="font-size: 1.25rem; color: #dc2626;">-60,80 €</strong>
    </div>
    <div>
      <span style="display: block; font-size: 0.8rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.03em;">Beneficio neto real</span>
      <strong id="res-neto" style="font-size: 1.35rem; color: #16a34a;">259,20 €</strong>
    </div>
    <div>
      <span style="display: block; font-size: 0.8rem; color: #64748b; text-transform: uppercase; letter-spacing: 0.03em;">TAE neta efectiva</span>
      <strong id="res-tae-neta" style="font-size: 1.25rem; color: #2563eb;">2,59 %</strong>
    </div>
  </div>

  <p id="res-detalle-tramo" style="margin-top: 14px; margin-bottom: 0; font-size: 0.85rem; color: #475569;">
    Tipo efectivo aplicado: <strong>19,00 %</strong> (tramo base del ahorro hasta 6.000 €).
  </p>
</div>

<script>
(function() {
  const inputCapital = document.getElementById('capital-inicial');
  const inputTae = document.getElementById('tae-bruta');
  const inputMeses = document.getElementById('plazo-meses');

  function calcularImpuestoAhorro(ganancia) {
    if (ganancia <= 0) return 0;
    const tramos = [
      { limite: 6000, tipo: 0.19 },
      { limite: 50000, tipo: 0.21 },
      { limite: 200000, tipo: 0.23 },
      { limite: 300000, tipo: 0.27 },
      { limite: Infinity, tipo: 0.30 }
    ];
    let impuesto = 0;
    let anterior = 0;
    for (const tramo of tramos) {
      if (ganancia > anterior) {
        const baseTramo = Math.min(ganancia, tramo.limite) - anterior;
        impuesto += baseTramo * tramo.tipo;
        anterior = tramo.limite;
      } else {
        break;
      }
    }
    return impuesto;
  }

  function formatoEuro(num) {
    return num.toLocaleString('es-ES', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + ' €';
  }

  function actualizar() {
    const capital = Math.max(0, parseFloat(inputCapital.value) || 0);
    const tae = Math.max(0, parseFloat(inputTae.value) || 0) / 100;
    const meses = Math.max(1, parseFloat(inputMeses.value) || 1);

    const anios = meses / 12;
    const bruto = capital * tae * anios;
    const impuestos = calcularImpuestoAhorro(bruto);
    const neto = bruto - impuestos;
    const taeNeta = capital > 0 ? ((neto / capital) / anios) * 100 : 0;
    const tipoEfectivo = bruto > 0 ? (impuestos / bruto) * 100 : 19;

    document.getElementById('res-bruto').textContent = formatoEuro(bruto);
    document.getElementById('res-impuestos').textContent = '-' + formatoEuro(impuestos);
    document.getElementById('res-neto').textContent = formatoEuro(neto);
    document.getElementById('res-tae-neta').textContent = taeNeta.toLocaleString('es-ES', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + ' %';
    document.getElementById('res-detalle-tramo').innerHTML =
      'Tipo efectivo aplicado: <strong>' + tipoEfectivo.toLocaleString('es-ES', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) + ' %</strong> según la escala progresiva del ahorro en España.';
  }

  [inputCapital, inputTae, inputMeses].forEach(el => el.addEventListener('input', actualizar));
  actualizar();
})();
</script>

## ¿Cuánto se queda Hacienda de los intereses de tu ahorro?

Cuando cobras intereses de una cuenta remunerada, un depósito o un pagaré en España, esos rendimientos tributan en la **base imponible del ahorro del IRPF**. El banco aplica una retención inicial del **19 %** al abonarte los intereses y, al hacer la declaración de la Renta, se ajusta el tramo total según tus ganancias acumuladas del año.

| Tramo de ganancia del ahorro | Tipo impositivo IRPF |
| :--- | :---: |
| Hasta 6.000 € | **19 %** |
| De 6.000 € a 50.000 € | **21 %** |
| De 50.000 € a 200.000 € | **23 %** |
| De 200.000 € a 300.000 € | **27 %** |
| Más de 300.000 € | **30 %** |

## Fiscalidad del ahorro y escenario político de cara a 2027

La escala de la base del ahorro es estatal en el territorio de régimen común, por lo que cualquier modificación en los tramos o retenciones afecta por igual a ahorradores de distintas comunidades. Si quieres ver cómo encaja este punto con el contexto económico actual, revisa nuestro análisis sobre el <a href="/blog/ganan-pp-y-vox-giro-economico-bolsillo-ahorro" style="color: #2563eb; text-decoration: underline;">giro económico y ahorro tras las elecciones</a>.

## Cómo aprovechar esta simulación para organizar tu dinero en enero

* **Compara siempre TAE neta, no solo bruta:** Restar el tramo fiscal correspondiente te permite ver cuánto dinero real entra en tu cuenta.
* **Evita comisiones que se coman los intereses:** Una comisión de mantenimiento puede anular todo el rendimiento de un capital pequeño.
* **Revisa el tratamiento fiscal de cada producto:** Las cuentas remuneradas y depósitos tributan al cobrar intereses, mientras que en fondos de inversión o monetarios puedes diferir el pago de impuestos hasta el momento del reembolso.

## Preguntas frecuentes

### ¿Se pagan impuestos por el capital ahorrado o solo por los intereses?
Solo tributan los **rendimientos o ganancias** generados (intereses, cupones o plusvalías), nunca el capital principal que ya tenías ahorrado.

### ¿Qué ocurre si tengo intereses en un banco extranjero?
Los rendimientos de cuentas o depósitos en entidades de la UE o del extranjero también tributan en el IRPF en España, aunque en algunos casos la entidad no practique retención en origen y debas declararlos íntegramente en la Renta.
