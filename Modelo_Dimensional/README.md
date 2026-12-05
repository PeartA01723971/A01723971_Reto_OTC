# Modelo dimensional

`02_modelo_dimensional.sql` crea y llena el modelo de Kimball que usa el tablero de Power BI. Corre en MySQL 8 y en SQL Server.

Es una constelación de tres tablas de hechos que comparten dimensiones:

- **Hechos:** `fact_asignacion` (un colaborador en un proyecto), `fact_habilidad_colaborador` (el nivel de un colaborador en una habilidad) y `fact_activo` (un equipo de cómputo y quién lo tiene).
- **Dimensiones:** departamento, rol, colaborador, cliente y proyecto, habilidad, activo y tiempo.

Los datos salen de las tablas limpias de [`Databases`](../Databases). El diseño lógico está explicado en la etapa 4, en [`Etapas_Reto`](../Etapas_Reto).

Trabajo del Equipo 3.
