# ¿Qué es Hilt?

**Hilt** es una librería de inyección de dependencias desarrollada y recomendada por Google. Está construido sobre Dagger y desde hace poco forma parte del framework nativo de Android.

La principal característica de Hilt es su facilidad de uso y la cantidad de código *boilerplate* que elimina con respecto a la integración de Dagger 2.

---

## ¿Por qué necesitamos inyección de dependencias?

Durante el desarrollo de un proyecto siempre se debe intentar aplicar el **Principio de Responsabilidad Única (SRP)**. Este principio es uno de los 5 principios **SOLID** que defiende que las entidades deben hacer solo una cosa, por lo tanto, solo tendrán una razón para cambiar. Esto hace que las entidades siempre sean más legibles, más fáciles de modificar y mucho más fáciles de testear.

Este principio acarrea una derivada: se crean muchos módulos con muchas dependencias entre ellos. Gestionar la creación de las dependencias dentro de las entidades es un problema:
*   Por un lado, no es posible ver desde fuera los colaboradores de las entidades.
*   Por otro lado, los módulos no pueden ser probados de forma completamente aislada ya que siempre se ejecutará código de creación de otro módulo. 

Para evitar esta problemática es imprescindible que cada módulo exponga sus dependencias.

---

## ¿Quién provee las dependencias?

Todos los módulos exponen sus dependencias a través de sus constructores, pero se necesita un componente adicional que les provea instancias de memoria de dichas dependencias. Dado que crear una pieza que se encargue de proveer todas las dependencias puede ser un trabajo muy laborioso, existen los **inyectores de dependencias**.

---

## ¿Qué es la inyección de dependencias?

En resumen, la inyección de dependencias no es más que una **forma automática de proveer dependencias** a los módulos que las requieran. Para requerirlas tienen que exponerlas por constructor.

Podemos imaginarnos al inyector de dependencias como el dependiente de una tienda de artículos:
1. Los **clientes** serían los módulos.
2. Los **artículos** serían las dependencias. 
3. Cada vez que un cliente quiera un artículo, el dependiente irá al almacén y se lo servirá.

El objetivo de Hilt es hacer todo este proceso muy sencillo e integrado con el framework nativo de Android.
