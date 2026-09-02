(aquí van las operaciones principales, diagrama conceptual de clases, Aggregates e invariantes)
Operaciones principales
1. Buscar un producto (por código de barras o texto)
2. Guardar un producto externo en la base propia
3. Agregar/administrar ítems en la despensa (cantidad, vencimiento, consumido)
4. Generar advertencias por preferencias/alérgenos
5. Configurar preferencias alimentarias del usuario

Aggregates

User Aggregate (perfil y preferencias — RF-01/02/03)
<<AggregateRoot>> User
  - displayName, email, role
<<ValueObject>> DietaryPreference
  - ingredientOrAllergenName

Product Aggregate (catálogo interno — RF-07/08/09)
<<AggregateRoot>> Product
  - barcode, name, brand, nutriScore, novaGroup
<<ValueObject>> AllergenTag
  - name

Pantry Aggregate (despensa — RF-10/11/13/14)
├── <<AggregateRoot>> Pantry
│     - ownerId
├── <<Entity>> PantryItem
│     - productId, expirationDate, consumed
├── <<Entity>> Note
│     - text, createdDate
└── <<ValueObject>> Quantity
      - amount, unit

<<DomainService>> PreferenceMatchService
<<ApplicationService>> CatalogApplicationService
<<ApplicationService>> PantryApplicationService
<<ApplicationService>> ProfileApplicationService
<<ApplicationService>> IntegrationMetricsApplicationService
<<Repository>> UserRepository
<<Repository>> ProductRepository
<<Repository>> PantryRepository

<img width="1354" height="376" alt="image" src="https://github.com/user-attachments/assets/5fd9e5d6-d6a7-4b3f-9a91-87b3e1029fac" />

https://mermaid.ai/app/projects/65a9a667-051a-4667-b2c1-55dc8fdc4d19/diagrams/e77cf7d0-872a-469d-a1d0-a5392ab17482/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiZTc3Y2Y3ZDAtODcyYS00NjlkLWExZDAtYTUzOTJhYjE3NDgyIiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc4ODM4OTA4OX0.u--pRDBAiFbSAqO7JAzBOIPde_3sqSAbrT638XREn0E?entryPoint=share-modal

Invariantes
1. Una Quantity no puede tener un amount negativo.
2. Un Product se identifica de forma única por su barcode; no se crean duplicados.
3. Un PantryItem pertenece a una única Pantry (un único usuario); ningún otro usuario puede leerlo o modificarlo.
4. Una advertencia sólo se genera con información disponible; si el Product no tiene alérgenos cargados, se marca como "no verificable" (no se asume ausencia de riesgo).
5. Un PantryItem marcado como consumido no se elimina automáticamente: se conserva como historial salvo eliminación explícita.
