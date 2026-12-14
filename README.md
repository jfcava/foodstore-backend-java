# Food Store — Backend & Motor de Persistencia (Java 21 + JPA/Hibernate)

Aplicación backend desarrollada en **Java 21** que modela el dominio completo y la persistencia relacional de un sistema de pedidos gastronómicos (usuarios, categorías, productos y órdenes con detalle de ítems), aplicando **arquitectura en capas**, **repositorio genérico**, **baja lógica** y **consultas JPQL**.

> **Cliente Web Complementario (TypeScript + Vite):** [jfcava/foodstore-frontend-ts](https://github.com/jfcava/foodstore-frontend-ts)

---

## Características Principales

* **Repositorio Genérico (`BaseRepository<T>`):** Abstracción de operaciones CRUD (`guardar`, `buscarPorId`, `listarActivos`, `eliminarLogico`) y manejo explícito de transacciones con `EntityManager` y `EntityTransaction`.
* **Superclase Mapeada (`Base`):** Herencia mediante `@MappedSuperclass` con generación automática de ID, marca de auditoría (`createdAt`) y bandera de baja lógica (`eliminado = false`).
* **Lógica de Dominio Encapsulada:** Entidad `Pedido` con implementación de la interfaz `Calculable`, gestión de colección `@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)` de `DetallePedido`, agrupación automática de ítems repetidos y recálculo dinámico de subtotales y total general.
* **Consultas JPQL & Reportes:** Búsqueda de usuarios por email (`Optional<Usuario>`), filtrado de pedidos por estado (`Estado`) y navegación mediante `JOIN` entre colecciones unidireccionales (`Usuario -> Pedido` y `Categoria -> Producto`).

---

## Stack Tecnológico

* **Lenguaje:** Java 21
* **Persistencia / ORM:** Jakarta Persistence API (JPA 3.1) + Hibernate ORM 6.4.4
* **Base de Datos:** H2 Database (modo archivo local: `./data/jpa_db;AUTO_SERVER=TRUE`)
* **Utilidades:** Project Lombok (`@SuperBuilder`, `@Getter`, `@Setter`)
* **Build Tool:** Gradle (Kotlin DSL + Gradle Wrapper)

---

## Estructura del Proyecto

```text
src/main/
├── java/com/tp/jpa/
│   ├── DTOs/
│   │   └── ItemTemporal.java           # DTO auxiliar para construcción de pedidos
│   ├── model/
│   │   ├── enums/                      # Estado, FormaPago, Rol
│   │   ├── Base.java                   # @MappedSuperclass (id, eliminado, createdAt)
│   │   ├── Calculable.java             # Contrato de cálculo de totales
│   │   ├── Categoria.java
│   │   ├── DetallePedido.java
│   │   ├── Pedido.java
│   │   ├── Producto.java
│   │   └── Usuario.java
│   ├── repository/
│   │   ├── BaseRepository.java         # Repositorio genérico abstracto
│   │   ├── CategoriaRepository.java
│   │   ├── PedidoRepository.java
│   │   ├── ProductoRepository.java
│   │   └── UsuarioRepository.java
│   ├── util/
│   │   └── JPAUtil.java                # Ciclo de vida de EntityManagerFactory
│   └── Main.java                       # Menú interactivo CLI y reportes
└── resources/META-INF/
    └── persistence.xml                 # Unidad de persistencia (parcial2PU)
```

---

## Ejecución Local

### Requisitos Previos
* **JDK 21** instalado (`JAVA_HOME` configurado).
* Soporte/plugin de **Lombok** habilitado si se ejecuta desde un IDE.

### Pasos
1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/jfcava/foodstore-backend-java.git](https://github.com/jfcava/foodstore-backend-java.git)
   cd foodstore-backend-java
   ```
2. **Compilar con Gradle Wrapper:**
   ```bash
   ./gradlew clean build
   ```
3. **Ejecutar la aplicación:**
   * Desde **IntelliJ IDEA / VS Code:** abrir `src/main/java/com/tp/jpa/Main.java` y ejecutar `Main.main()`.

---

## Autor

**Juan Franco Cavallieri** — [LinkedIn](https://www.linkedin.com/in/juan-franco-cavallieri/) · [GitHub](https://github.com/jfcava)  
*Tecnicatura Universitaria en Programación — Universidad Tecnológica Nacional (UTN)*
