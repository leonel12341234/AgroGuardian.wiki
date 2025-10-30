# 🧪 Wiki - Testing · AgroGuardian

## ✅ Revisión de requerimientos

### Objetivo general:

Desarrollar una aplicación web profesional que permita a productores agropecuarios gestionar sus silos de grano de manera eficiente, con funcionalidades como el control de capacidad, el historial de cargas y estimaciones de valor de mercado.

###  ✅Validación:

✔️ Los objetivos están claramente definidos.

✔️ Son alcanzables con los recursos disponibles (Python, SQLite/MySQL, HTML/CSS).

✔️ El sistema es útil y responde a una necesidad real del sector agropecuario.
| Módulo                        | ¿Qué se testea?                                          |
|------------------------------|----------------------------------------------------------|
| Registro                     | Que se creen usuarios nuevos correctamente               |
| Login                        | Que solo accedan usuarios con datos correctos            |
| Logout                       | Que al cerrar sesión se eliminen los datos de sesión     |
| Carga de datos de silos      | Que se guarden correctamente grano, capacidad y ocupación|
| Visualización en gráfico     | Que el gráfico refleje los datos cargados                |
| Historial de cargas          | Que muestre todas las entradas correctamente ordenadas   |
| Seguridad de contraseñas     | Que estén hasheadas y no en texto plano                  |
|  diseño     | Que se vea bien en PC, tablet y celular                                   |
| Base de datos (estructura)   | Que no haya datos duplicados o huérfanos                 |


### Hoja de Calculo con la planilla de testing:

[Hoja de Calculo](https://docs.google.com/spreadsheets/d/1MmLWtL18ztWKDWfX9qCohfkOtHGDn7FU_jHK1Cmr8Po/edit?usp=sharing)