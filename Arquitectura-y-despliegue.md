Arquitectura adoptada: monolito en capas (ABP Application Layered)

SmartPantry se desarrolla como un monolito en capas, siguiendo la estructura estándar de ABP.io.

Un único backend, un repositorio y un pipeline
Todo el backend (API, lógica de negocio y acceso a datos) se compila y despliega como una sola aplicación, no como servicios separados. Vive en un único repositorio de GitHub, y cualquier cambio pasa por un único pipeline de build/test antes de llegar a producción. Esto simplifica el desarrollo durante la cursada: no hay que coordinar despliegues de múltiples partes ni gestionar comunicación entre servicios independientes.

Separación lógica entre capas
Aunque todo se despliega junto, el código está organizado en capas con responsabilidades bien delimitadas, cada una dependiendo solo de la capa inferior:

Presentación (Angular): interfaz con la que interactúa el usuario.
Aplicación: coordina los casos de uso.
Dominio: contiene el modelo y las reglas de negocio.
Infraestructura: resuelve detalles técnicos como persistencia y acceso a servicios externos.

Responsabilidad de cada capa en SmartPantry

Application coordina los casos de uso: por ejemplo, cuando el usuario busca un producto, el CatalogApplicationService orquesta la llamada a Open Food Facts, decide si guardar el resultado y devuelve la respuesta — sin contener él mismo las reglas de negocio.
Domain contiene el modelo y las reglas: los Aggregates (Pantry, Product, User), sus invariantes y el PreferenceMatchService que compara alérgenos con preferencias viven acá, independientemente de cómo se guarden o se expongan.
EntityFrameworkCore resuelve la persistencia: traduce los Aggregates del dominio a tablas de SQL Server, sin que el dominio sepa cómo se guardan sus datos.
HttpApi/Host expone la API: recibe las peticiones HTTP del frontend y las traduce en llamadas a los Application Services.
Angular implementa la interfaz: consume esa API y le muestra al usuario la búsqueda, la despensa y las alertas.

No se utilizan microservicios
No hay módulos que se puedan desplegar, escalar o versionar de forma independiente. Toda la aplicación se levanta y se actualiza como una unidad.

Ventaja principal
Para el alcance de la cursada, esto reduce muchísimo la complejidad: no hay que resolver comunicación entre servicios, orquestación, ni infraestructura de despliegue distribuido. Se puede desarrollar, testear localmente y desplegar como un solo proyecto.

Riesgo principal
El riesgo es el acoplamiento interno: si el equipo no respeta los límites entre capas (por ejemplo, si Domain termina llamando directamente a EF Core, o si Application empieza a tener lógica de negocio que debería estar en Domain), se pierde el beneficio de la separación y el código se vuelve difícil de mantener y de testear de forma aislada.


<img width="661" height="221" alt="image" src="https://github.com/user-attachments/assets/7becbb4d-6bdb-4e31-949a-f1cc63a167d6" />

https://mermaid.ai/app/projects/65a9a667-051a-4667-b2c1-55dc8fdc4d19/diagrams/513c7232-4feb-4a45-afd2-34403f1d1e48/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiNTEzYzcyMzItNGZlYi00YTQ1LWFmZDItMzQ0MDNmMWQxZTQ4IiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc4ODM4ODkxNX0.-YOqO5lg3TDVNcE-1fObkGdNZOks7D0i0JampM71sNg?entryPoint=share-modal

<img width="670" height="189" alt="image" src="https://github.com/user-attachments/assets/79907db6-4086-43e3-b4a0-8df8786a05d1" />

https://mermaid.ai/app/projects/65a9a667-051a-4667-b2c1-55dc8fdc4d19/diagrams/0d0bdecf-8ce6-4a0a-8bee-5f883d8081fa/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiMGQwYmRlY2YtOGNlNi00YTBhLThiZWUtNWY4ODNkODA4MWZhIiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc4ODM4ODg3M30.h8syxkkzdj2QM8iTO0vlqqenyeuH7_KvXQt6eYqleQ8?entryPoint=share-modal


