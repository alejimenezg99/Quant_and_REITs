# Real estate cotizado en un portafolio diversificado

¿Qué le aporta el real estate cotizado (REITs y SOCIMIs) a un portafolio diversificado?

Este proyecto responde esa pregunta con herramientas de finanzas cuantitativas en Python: compara portafolios con y sin real estate cotizado en términos de rentabilidad, riesgo y diversificación.

## Estado

En construcción. Etapas previstas:

1. **Markowitz:** rentabilidades, volatilidad, correlaciones, frontera eficiente y portafolio tangente, con y sin REITs.
2. **Robustez:** backtest con rebalanceo, evaluación fuera de muestra y shrinkage de Ledoit-Wolf.
3. **Otros métodos:** pesos iguales, risk parity y efecto de la moneda (EUR, USD, COP).

## Cómo reproducirlo

Requiere [uv](https://docs.astral.sh/uv/).

```bash
git clone <url-del-repo>
cd Quant_and_REITs
uv sync
