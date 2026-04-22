# refactoring-lab — Zorro-post1-u6

## Capturas de Pantalla

### Antes
<img width="204" height="177" alt="image" src="https://github.com/user-attachments/assets/bbb2597d-0141-4a93-b699-c9ab0692dcce" />

### Despues
<img width="207" height="151" alt="image" src="https://github.com/user-attachments/assets/b3d486a4-724c-483d-9e69-58f8544ea01f" />


Laboratorio de refactorización: de un **God Object** a un diseño limpio
aplicando el **Principio de Responsabilidad Única (SRP)** de SOLID.

## Antipatrón Identificado: God Object

`GestorBiblioteca` es un God Object porque concentra **4 responsabilidades
distintas** en una sola clase, lo que le da 4 razones independientes para
cambiar — una violación directa del SRP:

| # | Responsabilidad | Razón de cambio |
|---|---|---|
| 1 | Gestión del catálogo de libros | Si cambia la lógica de búsqueda o almacenamiento |
| 2 | Gestión de socios | Si cambia la validación o el modelo de socio |
| 3 | Gestión de préstamos | Si cambian las reglas de negocio del préstamo |
| 4 | Generación de reportes | Si cambia el formato o contenido del reporte |

## Solución Aplicada: SRP (Single Responsibility Principle)

Cada responsabilidad se extrajo a su propia clase especializada:
GestorBiblioteca (God Object)
│
├──► CatalogoLibros — gestiona libros
├──► RegistroSocios — gestiona socios
├──► ServicioPrestamos — gestiona préstamos (inyecta CatalogoLibros + RegistroSocios)
└──► GeneradorReportes — genera reportes (inyecta los 3 anteriores)

## Clases de Dominio

`Libro` y `Socio` reemplazan los `String[]` del God Object, aportando
tipado fuerte, encapsulamiento y legibilidad.

## Requisitos

- Java 17+
- Maven 3.8+

## Ejecución

```bash
mvn compile
mvn exec:java
```
