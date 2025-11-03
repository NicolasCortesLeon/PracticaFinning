##  Práctica Finning

Este es el trabajo que fue hecho en mi práctica profesional en Finning durante Enero y Febrero de 2025, específicamente en el Centro de formación técnica bajo el área de Gestión Operacional y Reportabilidad en Antofagasta. En mi experiencia en la práctica pude idear 2 soluciones para el problema, una mediante Power Automate y PowerBI, y otra como Back-up usando Python.

Aquí se muestra el proceso en el cual se realizan 33 solicitudes HTTP a SharePoint mediante Power Automate, cuyas respuestas están en formato JSON. Power Automate utiliza la API de Microsoft, lo que permitió evitar la creación de una aplicación en Azure Active Directory (Azure AD). Esto se debe a que, por políticas de la empresa, la creación de aplicaciones en Azure AD debe ser solicitada formalmente, y el proceso de aprobación y respuesta suele ser largo. Por ello, no fue necesaria la creación de dicha aplicación.

![Image](https://github.com/user-attachments/assets/93c52ea4-b09d-4396-b18b-d0b62cdfc968)

Luego, todos los archivos json son almacenados en una carpeta de SharePoint, esto mediante acciones de PowerAutomate.

![Image](https://github.com/user-attachments/assets/4b937b79-5d3f-49b1-a780-8522ba0fefe4)

Posteriormente, mediante Power BI, se extraen los archivos almacenados en la carpeta de SharePoint. Power BI, además de permitir conexiones a servicios como APIs o carpetas en la nube (tipo Drive), también puede acceder a carpetas de SharePoint y procesar archivos en formato json. Gracias a estas capacidades, fue posible elaborar el reporte directamente a partir de los archivos generados.

![Image](https://github.com/user-attachments/assets/9538a610-f961-4a65-ad92-512ac2ef3e18)

La solución de respaldo (Back-up) reutiliza el flujo de procesos de la primera alternativa. La diferencia principal es que los archivos JSON son almacenados en una carpeta, ya sea en Google Drive o en OneDrive (Microsoft). Posteriormente, estos archivos pueden ser descargados mediante un notebook de Google Colab o desde una máquina virtual, para luego ser procesados y generar el reporte correspondiente.

![Image](https://github.com/user-attachments/assets/e830483f-d103-46ff-97e5-cdda0f590d9c)

El reporte final como se puede apreciar en el dashboard de PowerBI, tiene 2 etiquetas, para el nombre, y para el contrato, también un gráfico de barras donde se puede ver la cantidad de permisos por contrato, abajo una tabla para ver los nombres, tipo de permiso, en que contrato tiene dicho permiso y el correo del trabajador, además tiene un gráfico de barras para ver la proporción de permisos, y tenemos a la derecha 3 filtros, filtro por nombre, contrato y por tipo de permiso.

![Image](https://github.com/user-attachments/assets/90dd0c90-7530-4307-a3de-d6c5284a05fd)

Ahora vamos a ver la visualización del dashboard aplicando el filtro de tipo de permisos, podemos ver la cantidad de personas con Control total de todos los contratos, como también podríamos ver todas las personas que pueden editar o los que solamente pueden leer.

![Image](https://github.com/user-attachments/assets/ec822c85-e835-44e1-b254-46419f32ba8f)

Además, podemos ver que filtrando por contrato, podemos ver en en la gráfica de barras en que proporción se reparten los permisos, como también la tabla con todos los nombres y correos abajo de los permisos otorgados dentro del mismo contrato.

![Image](https://github.com/user-attachments/assets/b8b2d39e-5938-43e3-9cf1-2a508085ee86)

Y en la siguiente imagen podemos ver el filtro de nombre, se ve a qué contratos tiene acceso el usuario y además el tipo de permiso que tiene en cada respectivo contrato.

![Image](https://github.com/user-attachments/assets/e6caf5ae-faf5-493e-8332-1e9f2abce414)

Y se puede ver como sería interactuar con la tabla donde podemos obtener el email de las personas independientemente del filtro que se le aplique al dashboard.

![Image](https://github.com/user-attachments/assets/7ef93aab-a3b7-4b95-8cf3-ab5b1cc194e7)


Y por último aquí dejo mi propuesta de mejora para en otra ocasión poder por ejemplo no solo monitorear los permisos de los usuarios dentro de los sitios de SharePoint, sino que también poder monitorear los permisos de estos usuarios dentro de carpetas y archivos que estén dentro de estas carpetas. Cabe recalcar que le dejé al equipo con el que trabajé, un documento en el cual redacto el paso a paso del cómo poder llegar a concretar esta nueva funcionalidad.

![Image](https://github.com/user-attachments/assets/ad6dc9c3-b4be-4bce-8959-b46758ebfaef)
