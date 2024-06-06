<h2 align='center' >🚀 Programación - ISPC VANGUARD SYSTEM</h3>

Basándose en los _requerimientos funcionales del proyecto_ **ARGBroker Demo**, se solicita:
### 📍 Identificar las clases del sistema, atributos y métodos.

Estas son las Clases, Atributos y Métodos Identificados:
<!-- DESPLEGABLES -->
<details>
   <summary> 🚧 Clase Usuario </summary>

<div align="center" padding="3px" warp="warp">

| Usuario|
|-------|
| nombre: string|
| apellido: string|
| email: string|
| miPortafolio: Portafolio|
|<hr>|
| getNombre(nombre: String): void|
| obtenerPortafolio()|

</div>
</details>

<details>
   <summary> 🚧 Clase Portafolio </summary>

<div align="center" padding="3px" warp="warp">

| Portafolio|
|-------|
| totalInvertido: float|
| saldoCuenta: float|
| numeroAccionesCompradas: int|
| valorComprometido: float|
| ganancia: float|
| perdida: float|
| moneda: Moneda|
| acciones: array[Accion]|
|<hr>|
| getNombre(nombre: String): void|
| getTotalInvertido()|
| getSaldoCuenta()|
| getNumeroAccionesCompradas()|
| getValorComprometido()|
| getGanancia()|
| getPerdida()|
| getMoneda()|
| calcularTotalInvertido()|
| calcularSaldoCuenta()|
| calcularNumeroAccionesCompradas()|
| calcularGanancia()|
| calcularPerdida()|
| conocerMoneda()|
| conocerAccion()|

</div>
</details>

<details>
   <summary> 🚧 Clase Acción</summary>

<div align="center" padding="3px" warp="warp">

| Accion|
|-------|
| ultimaOperacion: float|
| variacionDiaria: float|
| cantidadCompradaDiaria: int|
| precioaActualVenta: float|
| precioActualCompra: float|
| precioApertura: float|
| precioMinimoDelDia: float|
| precioMaximoDelDia: float|
| ultimoCierre: float|
| montoTotalOperado: float|
| operacion: Operacion|
| empresa: Empresa|
|<hr>|
| getUltimaOperacion()|
| getCantidadCompradaDiaria()|
| getVariacionDiaria()|
| getPrecioActualVenta()|
| getPrecioActualCompra()|
| getPrecioApertura()|
| getPrecioMinimoDelDia()|
| getPrecioMaximoDelDia()|
| getUltimoCierre()|
| calcularVariacionDiaria()|
| calcularMontoTotalOperado()|
| conocerOperacion()|
| conocerEmpresa()|

</div>
</details>

<details>
   <summary> 🚧 Clase Moneda</summary>

<div align="center" padding="3px" warp="warp">

| Moneda |
|-------|
| nombre: string|
| descripcion: string|
| paisEnQueOpera: Pais|
|<hr>|
| getNombre(nombre: String): void|
| conocerPais()|

</div>
</details>

<details>
   <summary> 🚧 Clase Pais</summary>

<div align="center" padding="3px" warp="warp">

| Pais |
|-------|
| nombre: string|
| descripcion: string|
|<hr>|
| getNombre()|

</div>
</details>

<details>
   <summary> 🚧 Clase Empresa</summary>

<div align="center" padding="3px" warp="warp">

| Empresa |
|-------|
| nombre: string|
| descripcion: string|
| simbolo: string|
| pais: Country|
| direccion: string|
|<hr>|
| getNombre(nombre: String): void|
| getSimbolo()|
| conocerPais()|

</div>
</details>

<details>
   <summary> 🚧 Clase Broker</summary>

<div align="center" padding="3px" warp="warp">

| Broker |
|-------|
| nombre: string|
| comision: float|
|<hr>|
| calcularComision()|

</div>
</details>

<details>
   <summary> 🚧 Clase Operación</summary>

<div align="center" padding="3px" warp="warp">

| Operacion |
|-------|
| nombre: string|
| descripcion: string|
|<hr>|
| getNombre(nombre: String): void|

</div>
</details>

***
### 📍 Nombrar las clases, atributos y métodos en base a la nomenclatura acordada con el equipo.

La Nomeclatura que se decidio utilizar con el equipo de trabajo es la siguiente:

* **Clases**: Nombres en mayúscula inicial y concatenación de palabras con mayúscula inicial (CamelCase).
* **Atributos**: Nombres en minúscula inicial, usando camelCase.
* **Métodos**: Nombres en minúscula inicial, usando camelCase.
* **Constantes**: Nombres en mayúscula con guiones bajos para separar palabras.

***
### 📍 Identificar las relaciones entre clases.

- Un usuario **(Usuario)** tiene un portafolio **(Portafolio)**.
- Un portafolio tiene una o más acciones **(Accion)**, a su vez trabaja con una moneda **(Moneda)**.
- Una moneda **(Moneda)** opera en un país **(Pais)**.
- Una acción **(Accion)** pertenece a una compañía **(Empresa)**, asimismo a cada acción se le puede realizar una operación **(Operacion)** que puede ser de compra o venta.
- Por último, el Broker cobra de cada operación realizada sobre las acciones una comisión **(comision)** que es del 1,5% del total del importe operado.


***
### 📍 Realizar el diagrama de clases mediante herramientas como draw.io, lucidchart, creately, miro u otro.

![Diagrama ARGBroker](https://github.com/ISPC-Vanguard-Systems/ARG-Broker/assets/66336817/73536dd4-eaac-4980-91b0-b6a8011803ff)


***