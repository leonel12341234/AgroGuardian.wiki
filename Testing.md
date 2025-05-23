# 🧪 Wiki - Testing · AgroGuardian

## ✅ Revisión de requerimientos

### Objetivo general:

Desarrollar una aplicación web profesional que permita a productores agropecuarios gestionar sus silos de grano de manera eficiente, con funcionalidades como el control de capacidad, el historial de cargas y estimaciones de valor de mercado.

###  ✅Validación:

✔️ Los objetivos están claramente definidos.

✔️ Son alcanzables con los recursos disponibles (Python, SQLite/MySQL, HTML/CSS).

✔️ El sistema es útil y responde a una necesidad real del sector agropecuario.

| Nº | Funcionalidad                                      | Validado |
|----|---------------------------------------------------|----------|
| 1  | Registro de usuario                               | ✅       |
| 2  | Inicio de sesión con validación                   | ✅       |
| 3  | Cierre de sesión                                  | ✅       |
| 4  | Registro de silo con tipo de grano                | ✅       |
| 5  | Ingreso de capacidad y ocupación                  | ✅       |
| 6  | Cálculo automático de porcentaje de ocupación     | ✅       |
| 7  | Estimación del valor según mercado                | ✅       |
| 8  | Visualización de estado en gráfico                | ✅       |
| 9  | Historial de cargas anteriores                    | ✅       |
| 10 | Interfaz responsive para PC y móvil               | ✅       |


## ✅ Revisión de presentación visual de un diseño

 revisamos lo que tenemos hasata ahora  por los integrantes del equipo, simulando el recorrido del usuario dentro del sistema. Se validaron:

Navegación fluida entre pantallas

Posicionamiento lógico de botones

Jerarquía visual clara

Formularios simples y accesibles

Identidad visual coherente con el ámbito agropecuario

No se detectaron errores graves ni problemas de usabilidad.

## ✅ Verificación del diseño de base de datos

| Criterio                          | Resultado | Comentario                                            |
|----------------------------------|-----------|-------------------------------------------------------|
| Redundancia de datos             | ❌         | No hay información repetida innecesariamente         |
| Relaciones clave definidas       | ✅         | Las FK están correctamente definidas                 |
| Tipos de datos adecuados         | ✅         | Capacidad y ocupación son enteros                    |
| Normalización (hasta 3FN)        | ✅         | La base está normalizada correctamente               |
| Nombres de tablas y columnas     | ✅         | Claros, coherentes y representativos                 |
