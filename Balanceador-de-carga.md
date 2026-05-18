# Servicio de lenguaje
> **¿Por qué balancear el Servicio de Lenguaje y no los contenedores LSP?**
> Cada contenedor LSP es efímero y específico de un proyecto: el multiplexor interno está
> diseñado para ser usado por un solo proyecto a la vez. El Servicio de Lenguaje (FastAPI)
> es quien gestiona qué contenedor corresponde a cada `project_id`, por lo que es la capa
> correcta para escalar horizontalmente.