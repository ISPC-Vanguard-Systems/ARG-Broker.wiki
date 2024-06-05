## Programación - ISPC VANGUARD SYSTEM
Basándose en los _requerimientos funcionales del proyecto_ **ARGBroker Demo**, se solicita:
1. Identificar las clases del sistema, atributos y métodos.

Estas son las Clases, Atributos y Métodos Identificados:

**Clase Usuario**

| Usuario|
|-------|
| nombre: string|
| apellido: string|
| email: string|
| miPortafolio: Portafolio|
|<hr>|
| getNombre(nombre: String): void|
| obtenerPortafolio()|

**Clase Portafolio**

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

**Clase Accion**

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

**Clase Moneda**

| Moneda |
|-------|
| nombre: string|
| descripcion: string|
| paisEnQueOpera: Pais|
|<hr>|
| getNombre(nombre: String): void|
| conocerPais()|

**Clase Pais**

| Pais |
|-------|
| nombre: string|
| descripcion: string|
|<hr>|
| getNombre()|

**Clase Empresa**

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

**Clase Broker**

| Broker |
|-------|
| nombre: string|
| comision: float|
|<hr>|
| calcularComision()|

**Clase Operacion**

| Operacion |
|-------|
| nombre: string|
| descripcion: string|
|<hr>|
| getNombre(nombre: String): void|

***
2. Nombrar las clases, atributos y métodos en base a la nomenclatura acordada con el
equipo.

La Nomeclatura que se decidio utilizar con el equipo de trabajo es la siguiente:

* **Clases**: Nombres en mayúscula inicial y concatenación de palabras con mayúscula inicial (CamelCase).
* **Atributos**: Nombres en minúscula inicial, usando camelCase.
* **Métodos**: Nombres en minúscula inicial, usando camelCase.
* **Constantes**: Nombres en mayúscula con guiones bajos para separar palabras.

***
3. Identificar las relaciones entre clases.

- Un usuario **(Usuario)** tiene un portafolio **(Portafolio)**.
- Un portafolio tiene una o más acciones **(Accion)**, a su vez trabaja con una moneda **(Moneda)**.
- Una moneda **(Moneda)** opera en un país **(Pais)**.
- Una acción **(Accion)** pertenece a una compañía **(Empresa)**, asimismo a cada acción se le puede realizar una operación **(Operacion)** que puede ser de compra o venta.
- Por último, el Broker cobra de cada operación realizada sobre las acciones una comisión **(comision)** que es del 1,5% del total del importe operado.


***
4. Realizar el diagrama de clases mediante herramientas como draw.io, lucidchart, creately, miro u otro.

![Diagrama ARGBroker](https://github.com/ISPC-Vanguard-Systems/ARG-Broker/assets/66336817/73536dd4-eaac-4980-91b0-b6a8011803ff)


***