# Obtén Google Earth Engine

*Nota: Esta traducción fue generada automáticamente y puede contener errores o imprecisiones. Consulta la [versión original en inglés](https://geo-di-lab.github.io/emerge-geoai/docs/ch1/lesson2.html).*

```{note}
Recomendamos usar una dirección `@gmail.com` en lugar de un correo institucional .org o .edu. Esto se debe a que Google Cloud puede ofrecer opciones distintas según la configuración de tu correo institucional. Por eso, encontramos que Gmail puede ser lo mejor para trabajar con Google Earth Engine con fines educativos.
```

1. Ve a <a href="https://console.cloud.google.com/earth-engine" target="_blank" rel="noopener noreferrer">console.cloud.google.com/earth-engine</a> e inicia sesión en tu cuenta de Google si aún no lo has hecho. Haz clic en {guilabel}`Registrar` debajo de "Registra tu proyecto de Cloud".
![Página de bienvenida a Earth Engine](gee_1.png)

2. Haz clic en {guilabel}`Crear proyecto`
![Página para crear un proyecto](gee_2.png)

3. Escribe un nombre como "emerge-lessons" y haz clic en {guilabel}`Crear`. Este nombre es el ID de tu proyecto. Si usas un correo .edu o institucional, esta página puede verse diferente y podrías tener otras opciones o limitaciones.
![Página de proyecto nuevo](gee_3.png)
```{important}
¡Anota el ID de tu proyecto! Es posible que aparezcan algunos números después de lo que escribiste, como emerge-lessons-359891
```

4. Haz clic en {guilabel}`Comenzar` debajo de "Comprueba si eres apto para el uso no comercial".
![Página de configuración de Google Cloud](gee_4.png)

5. Completa la serie de preguntas cortas de la siguiente manera:

> En "Selecciona el tipo de organización", elige "Instructor o alumno de Earth Engine" y haz clic en {guilabel}`siguiente`.

> En "Comprueba la idoneidad no comercial", elige "Participante" en la primera pregunta y luego escribe la fecha en que comenzarás las lecciones, así como la fecha en que esperas terminar. Si aún no estás seguro, puedes poner "09/01/2026". Si más adelante necesitas más tiempo, puedes actualizarla. Haz clic en {guilabel}`Comprobar idoneidad`

> Debería decir {fa}`circle-info` **Según tus respuestas, eres apto para el uso no comercial de Earth Engine.**

> Haz clic en {guilabel}`Siguiente` para ir a **Elige tu plan**. En "Selecciona un nivel de cuota", puedes elegir **Community**.

> En "Describe tu trabajo", debajo de "¿Usarás Earth Engine para alguno de los siguientes fines? *", elige "Aula o educación" y haz clic en {guilabel}`Aceptar`. Luego haz clic en {guilabel}`Siguiente`

> Tu pantalla debería verse como la de abajo:
![Página de registro de Earth Engine](gee_5.png)

6. En la ventana emergente que aparece, haz clic en {guilabel}`Habilitar` para habilitar la API de Earth Engine.
![Habilitar las API requeridas](gee_6.png)

7. Deberías ver la página de abajo. Ya puedes cerrar esta pestaña.
![Página que indica que el proyecto de Cloud está registrado](gee_7.png)

¡Ya creaste tu proyecto de Cloud y habilitaste la API! Pasa a la siguiente sección para empezar a ejecutar Google Earth Engine en Google Colab.