# Introducción

En la arquitectura de **microservicios**, los sistemas se descomponen en pequeños servicios independientes que se comunican entre sí para cumplir con los requisitos de negocio. A diferencia de las arquitecturas monolíticas, los microservicios permiten un desarrollo y despliegue más flexible, escalabilidad independiente de los componentes, y una mayor resiliencia. Sin embargo, esta arquitectura trae consigo nuevos desafíos, como la gestión de la comunicación entre servicios, la tolerancia a fallos, y la administración de la complejidad en sistemas distribuidos.

Para abordar estos retos, se utilizan diversos patrones de diseño que promueven la robustez, la escalabilidad y la flexibilidad de las aplicaciones basadas en microservicios. Estos patrones ayudan a manejar las fallas, el descubrimiento de servicios, la coordinación y la comunicación entre los diferentes componentes del sistema.

## 1. Circuit Breaker

El patrón **Circuit Breaker** es una técnica para prevenir el agotamiento de recursos cuando un servicio externo está fallando. Este patrón envuelve las llamadas a servicios externos y, si un servicio falla repetidamente, el circuito se "abre", evitando nuevas llamadas hasta que el sistema recupere su estabilidad. Esto mejora la resiliencia de un sistema al evitar sobrecargar servicios que ya están en fallo.

### Ejemplo en Java con Spring Boot:



### Caso de uso:

Este patrón se utiliza cuando se interactúa con servicios que pueden estar inestables o inactivos, para evitar sobrecargar el sistema con intentos repetidos de llamadas fallidas.

## 1. API Gateway

El **API Gateway** actúa como un punto de entrada único para las peticiones a los microservicios. Facilita la agregación y el enrutamiento de solicitudes, la gestión de autenticación y la implementación de políticas de seguridad. Además, permite la simplificación de la interacción entre clientes y microservicios.

## Ejemplo en Java con Spring Boot:

`@SpringBootApplication
public class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }

    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("user_service", r -> r.path("/user/**")
                        .uri("lb://USER-SERVICE"))
                .route("order_service", r -> r.path("/order/**")
                        .uri("lb://ORDER-SERVICE"))
                .build();
    }
}
`