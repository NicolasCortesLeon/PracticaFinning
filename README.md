##  Práctica Finning

Este es el trabajo que fue hecho en mi práctica profesional en Finning durante Enero y Febrero de 2025, específicamente en el Centro de formación técnica bajo el área de Gestión Operacional y Reportabilidad en Antofagasta. En mi experiencia en la práctica pude idear 2 soluciones para el problema, una mediante Power Automate y PowerBI, y otra como Back-up usando Python.

Aquí se muestra el proceso en el cual se realizan 33 solicitudes HTTP a SharePoint mediante Power Automate, cuyas respuestas están en formato JSON. Power Automate utiliza la API de Microsoft, lo que permitió evitar la creación de una aplicación en Azure Active Directory (Azure AD). Esto se debe a que, por políticas de la empresa, la creación de aplicaciones en Azure AD debe ser solicitada formalmente, y el proceso de aprobación y respuesta suele ser largo. Por ello, no fue necesaria la creación de dicha aplicación.

![Image](https://github.com/user-attachments/assets/93c52ea4-b09d-4396-b18b-d0b62cdfc968)

Luego, todos los archivos json son almacenados en una carpeta de SharePoint, esto mediante acciones de PowerAutomate.

![Image](https://github.com/user-attachments/assets/4b937b79-5d3f-49b1-a780-8522ba0fefe4)

Posteriormente, mediante Power BI, se extraen los archivos almacenados en la carpeta de SharePoint. Power BI, además de permitir conexiones a servicios como APIs o carpetas en la nube (tipo Drive), también puede acceder a carpetas de SharePoint y procesar archivos en formato json. Gracias a estas capacidades, fue posible elaborar el reporte directamente a partir de los archivos generados.

![Image](https://github.com/user-attachments/assets/9538a610-f961-4a65-ad92-512ac2ef3e18)

Por último, la solución de respaldo (Back-up) reutiliza el flujo de procesos de la primera alternativa. La diferencia principal es que los archivos JSON son almacenados en una carpeta, ya sea en Google Drive o en OneDrive (Microsoft). Posteriormente, estos archivos pueden ser descargados mediante un notebook de Google Colab o desde una máquina virtual, para luego ser procesados y generar el reporte correspondiente.

![Image](https://github.com/user-attachments/assets/e830483f-d103-46ff-97e5-cdda0f590d9c)
