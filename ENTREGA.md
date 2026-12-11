# Entrega: Git en pareja

> Copiad esta plantilla como `ENTREGA.md` en la raíz de vuestro repositorio y sustituid todas las indicaciones por vuestro contenido.

## Pareja y repositorio

- Integrante A: Andrés Santos Couso
- Usuario de GitHub de A: AclNorth
- Integrante B: Anthony Álvarez Alfonso
- Usuario de GitHub de B: Anthonyalvarez94
- Repositorio compartido: https://github.com/AclNorth/practica-git-pareja

## Pull requests

| Propuesta | Enlace | Autoría | Revisión | Resultado |
| --- | --- | --- | --- | --- |
| Saludo B (primera en integrarse) |https://github.com/AclNorth/practica-git-pareja/pull/2 | B | A |Aprobada y fusionada (merge) sin conflictos. |
| Saludo A y resolución |https://github.com/AclNorth/practica-git-pareja/pull/1 | A | B | Conflicto resuelto, aprobada y fusionada.|
| Mejora propia del reto final | https://github.com/AclNorth/practica-git-pareja/pull/3| B | A |Aprobada y fusionada tras revisión. |

El enlace a la PR de esta documentación se entregará también en el aula virtual.

Para el reto final no hacen falta capturas adicionales: su PR debe explicar qué cambia, por qué y cómo probarlo, y mostrar la revisión de la otra persona.

## Evidencias explicadas

Guardad las imágenes en `evidencias/`. Para cada evidencia, indicad quién ejecutó la operación, qué ocurrió y qué demuestra. Sustituid los nombres de archivo de ejemplo por los reales.

### 1. Push de A rechazado sin conflicto posterior

![Push de A rechazado](evidencias/01-push-rechazado.png)

Explicación:
Intenté subir mis cambios a GitHub con "git push", pero el sistema me lo rechazó porque mi compañero acababa de subir los suyos un momento antes y yo aún no tenía mi proyecto actualizado. Para arreglarlo, primero me descargué lo que había hecho mi compañero, junté su trabajo con el mío (como habíamos editado archivos diferentes no hubo ningún conflicto) y volví a subirlo todo ya unido. Esto demuestra que Git protege el repositorio para que no pises ni borres sin querer el trabajo de tu compañero.


### 2. Conflicto de color antes de resolver

![Marcas del conflicto y estado](evidencias/02-conflicto-color.png)

Explicación:
Al hacer un git push origin main, Git no nos deja subir los cambios porque en GitHub hay cambios que nosotros todavía no tenemos.
Para solucionarlo, hacemos un git pull --no-rebase origin main, que descarga los cambios de GitHub e intenta juntarlos con los nuestros.
Al hacerlo, aparece un conflicto en style.css, porque nosotros y la otra persona hemos cambiado la misma parte del archivo.
Git no sabe qué versión dejar, así que tenemos que decidirlo nosotros y arreglarlo manualmente.
Así que entre los dos hemos decidido poner el color naranja.

### 3. Integración de las ramas del nivel 2

![Gráfico de ramas](evidencias/03-grafico-ramas.png)

Explicación:
Esta captura la saqué desde mi terminal después de terminar las tareas del nivel 2. En el gráfico de "git log" se ve cómo tanto mi compañero como yo trabajamos por separado en nuestras propias ramas ("mejora/pie" para añadir el pie de la tarjeta y "mejora/movil" para adaptarla a pantallas pequeñas) y cómo ambas se fueron integrando poco a poco en la rama principal ("main"). Esto demuestra que trabajar con ramas independientes nos permite avanzar en paralelo sin pisarnos el trabajo y mantener todo el historial bien ordenado.

### 4. Conflicto de la PR de A y revisión de la resolución

![Conflicto del saludo](evidencias/04-conflicto-saludo.png)

![Revisión posterior a la resolución](evidencias/05-revision.png)

Enlace al comentario o revisión: https://github.com/AclNorth/practica-git-pareja/pull/1#pullrequestreview-6284543754

Explicación: 
Al terminar todas las mejoras y *Pull Requests*, tanto mi compañero como yo actualizamos nuestras ramas "main" locales y comprobamos el resultado. En la primera imagen se ve la página web final funcionando en el navegador con todas las aportaciones de los dos integradas (el diseño adaptado, el color acordado, el botón actualizado y el saludo conjunto). En las capturas de nuestras terminales se muestra que ambos tenemos el árbol de trabajo limpio (git status) y exactamente el mismo identificador de último commit ("git rev-parse HEAD" -> "5a1fbccbafb166bc23fbf6d90da3f89c511e9ca1"). Esto demuestra que el proyecto final funciona correctamente y que nuestros repositorios locales y el remoto de GitHub están totalmente sincronizados en la misma versión.

### 5. Resultado final y sincronización

![Web final](evidencias/06-web-final.png)

Incluid también una captura de cada terminal con `git status` y `git rev-parse HEAD`, o una imagen legible que reúna ambas:

![Comprobación de A](evidencias/07-estado-a.png)

![Comprobación de B](evidencias/08-estado-b.png)

Explicación:
**Explicación:**
Al acabar todo, mi compañero y yo actualizamos nuestros proyectos desde "main" para comprobar el resultado. En la primera foto se ve la web terminada con todos nuestros cambios unidos (el color naranja, el nuevo texto del botón y el pie de página). En las fotos de nuestras terminales se ve que ninguno tiene cambios pendientes ("git status") y que ambos tenemos exactamente el mismo código del último guardado ("git rev-parse HEAD" -> "5a1fbccbafb166bc23fbf6d90da3f89c511e9ca1"). Esto demuestra que la web funciona bien y que nuestros dos ordenadores y GitHub tienen exactamente la misma versión.


## Respuestas razonadas

### Pregunta 1. Rechazo sin conflicto

¿Por qué se rechazó el push de A si no habíais editado el mismo archivo? ¿Qué hicieron `fetch`, `merge` y `push`? ¿Qué permitió observar `log`?

- Redacta: A
- Revisa: B
- Respuesta: El push de A se rechazó porque B había subido antes un cambio a main, así que la copia local de A estaba desactualizada. Aunque tocamos archivos distintos, Git bloquea el push para no pisar el trabajo que ya estaba subido en GitHub.Con git fetch descargamos lo nuevo que había en GitHub sin tocar todavía nuestros archivos; luego con git merge juntamos los cambios de B con los de A en un mismo punto, y al final git push ya nos dejó subirlo todo sin problema. Al tirar git log, pudimos ver claramente en el gráfico cómo el historial se había dividido en dos caminos distintos (uno de A y otro de B) y luego se volvían a juntar en un único commit.

### Pregunta 2. Conflicto de contenido

¿En qué se diferencia este caso del anterior? ¿En qué momento apareció el conflicto: al hacer push o al integrar? ¿Qué papel tuvieron `add` y `commit` al resolverlo?

- Redacta: B
- Revisa: A
- Respuesta: La diferencia con el caso anterior es que antes tocamos sitios distintos y Git los juntó solo, pero aquí los dos cambiamos exactamente la misma línea con textos distintos, así que Git no sabía cuál de los dos dejar.El conflicto saltó al hacer git merge (al intentar juntar las ramas), no en el push. Al pasar esto, Git paró la mezcla y metió las marcas (<<<<<<<, =======, >>>>>>>) dentro del archivo para que lo arregláramos a mano. Una vez borradas las marcas y dejado el texto acordado, usamos git add para avisar a Git de que el conflicto ya estaba arreglado, y git commit para cerrar esa mezcla y dejarla guardada en el historial.

### Pregunta 3. Trabajo en ramas

¿Por qué subir una rama no cambió `main`? ¿A qué rama afectó cada merge? ¿Para qué sincronizó A su `main` antes de integrar el pie?

- Redacta: A
- Revisa: B
- Respuesta: Subir una rama nueva no cambia main porque cada rama funciona por separado, como una copia independiente donde puedes hacer pruebas sin estropear la versión principal hasta que decidas juntarlas.Cada merge afecta únicamente a la rama en la que estás metido en ese momento (HEAD), que es la que recibe los cambios de la otra. Por eso A tuvo que actualizar primero su main antes de integrar la rama del pie: para asegurarse de tener todo lo último que se había subido a GitHub, no perder cambios anteriores y evitar que luego le diera error al hacer el push.

### Pregunta 4. Pull requests y revisión

¿Qué diferencia hay entre hacer push de una rama, abrir una PR, aprobarla e integrarla? ¿Por qué fue necesario probar y revisar el resultado de la resolución antes de integrar la PR de A?

- Redacta: B
- Revisa: A
- Respuesta: Hacer push de una rama: es simplemente subir tus cambios a GitHub en tu propia rama, sin meterlos todavía en main.
  Abrir una PR: es pedirle a tu compañero que revise esos cambios antes de juntarlos.
  Aprobarla (Approve): es darle el visto bueno después de revisar el código y probar que va bien.
  Integrarla (Merge): es el paso final donde ya se meten definitivamente esos cambios dentro de main.

### Pregunta 5. Comparar formas de colaborar

Comparad el trabajo directo en `main`, las ramas con merge local y las PR. ¿Qué errores ayuda a detectar cada forma de trabajo? ¿Cuál elegiríais para un proyecto con más personas y por qué?

- Redacta: A y B
- Revisa: Ambos
- Respuesta: Trabajar directo en main: es lo más rápido, pero muy arriesgado porque si alguien sube algo a medias o con fallos rompe el proyecto para todos; solo te avisa si dos suben cosas a la vez.
  Ramas con merge local: te deja trabajar sin molestar a main y arreglar conflictos en tu ordenador antes de subir nada, pero nadie revisa lo que haces antes de integrarlo.
  Pull Requests (PR): es la forma más segura porque, además de separar cada mejora en su propia rama, obliga a que otra persona lea el código y lo pruebe antes de mezclarlo, pillando fallos que a ti se te hayan podido pasar.

## Reflexiones individuales

### Integrante A

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:
Al principio me lié un poco con el flujo de las Pull Requests: no tenía claro si debía revisar y aprobar en la web antes o después de probar el código de mi compañero con los comandos en la terminal, ni en qué PR tenía que darle a Submit review. Revisando el enunciado y fijándome en las pestañas de GitHub entendí que primero hay que bajar la rama con --detach para probarla en local, y luego ir a la PR del compañero para dejar el comentario y aprobarla. Para colaborar mejor en el futuro, me aseguraría de leer todo el bloque de pasos antes de empezar a pulsar botones y dejaría claro con mi pareja quién revisa primero para no cruzarnos.

### Integrante B

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví: 
La mayor dificultad fue cuando intenté integrar la Pull Request de A después de que resolviera el conflicto, porque GitHub nos daba un error de servidor caído (503 / service unavailable) al pulsar el botón verde de Merge pull request. Comprobamos que no era un fallo de nuestro código, sino un problema temporal de la web de GitHub, así que lo solucionamos haciendo el merge manualmente desde la terminal (git merge --no-ff) y subiéndolo a main, lo que cerró la PR automáticamente. Para colaborar mejor, aprendí que es importante conocer también los comandos de terminal para no quedarse bloqueado si falla la interfaz web y avisar siempre al compañero antes de tocar main.

## Comprobación de la pareja

- [X] Hemos comprobado que todos los enlaces y las imágenes funcionan en GitHub.
- [X] No hay credenciales, contraseñas ni datos personales innecesarios en las capturas.
- [X] Se ven aportaciones y revisión de ambas personas.
- [X] B ha resuelto el conflicto de color y A el del saludo; la pareja ha revisado el resultado.
- [X] La PR del reto final está integrada y contiene descripción, prueba y revisión concreta.
- [X] Hemos probado la web final.
