# ESTADO

## Etapa actual
Sesión 0 terminada. Siguiente: Módulo 1 (Diversificación), sesión 1.

## Hecho
- Sesión 0: repositorio git, proyecto uv con Python 3.14, .gitignore comentado, README inicial y repo público en GitHub.
- Dependencias: pandas, numpy y matplotlib; de desarrollo, ipykernel y pytest.
- Plan rehecho en 30 sesiones y 4 módulos siguiendo el temario del curso de Asset Management.

## Decisiones
- Pregunta: ¿qué le aporta el real estate cotizado (REITs y SOCIMIs) a un portafolio diversificado?
- Hilo conductor: se parte de un Markowitz estático y cada modelo nuevo nace de una limitación del anterior. El código se amplía, no se rehace.
- Plan en 4 módulos: diversificación, factores, aseguración y cobertura/renta fija. Primera versión publicable en la sesión 14.
- El backtest va antes que pesos iguales y risk parity, para demostrar primero que Markowitz falla fuera de muestra.
- Entorno con uv: pyproject.toml y uv.lock sustituyen a requirements.txt (se puede generar con `uv export`).
- Python 3.14 (3.15 era muy reciente).
- Las librerías se añaden cuando una sesión las necesita.
- El README crece con el proyecto: no describe lo que aún no existe.
- CLAUDE.md queda solo en local (.gitignore) porque contiene datos personales.
- Material del curso: solo lo que hay en la carpeta. Los temas sin material (desde CPPI) se investigan a partir del programa.

## Dudas
- ¿Se suben a GitHub los datos de precios descargados? (decidir en la sesión 1)

## Siguiente paso
Sesión 1: elegir activos, periodo y moneda, y descargar precios. Pendiente menor: cambiar `<url-del-repo>` en el README por la URL real.
