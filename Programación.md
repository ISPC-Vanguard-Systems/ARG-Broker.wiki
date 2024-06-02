## Programación - ISPC VANGUARD SYSTEM
Basándose en los _requerimientos funcionales del proyecto_ **ARGBroker Demo**, se solicita:
1. Identificar las clases del sistema, atributos y métodos.
### Clases, Atributos y Métodos Identificados:

***

### Clase Usuario

**Atributos**:

nombre: String

apellido: String

email: String

miPortfolio: Portfolio

**Métodos**:

getNombre(nombre: String): void

obtenerPortfolio()

### Clase Portfolio

**Atributos**:

totalInvertido: int

saldoCuenta: int

numeroAccionesCompradas: int

valorComprometido: int

ganancia: int

perdida: int

moneda: Moneda

acciones: array[Accion]

**Métodos**:

getTotalInvertido()

getSaldoCuenta()

getNumeroAccionesCompradas()

getValorComprometido()

getGanancia()

getPerdida()

getMoneda()

calcularTotalInvertido()

calcularSaldoCuenta()

calcularNumeroAccionesCompradas()

calcularGanancia()

calcularPerdida()

conocerMoneda()

conocerAccion()

### Clase Accion

**Atributos**:

totalInvertido: int

ultimaOperacion: int

variacionDiaria: int

cantidadCompradaDiaria: int

precioaActualVenta: int

precioActualCompra: int

precioApertura: int

precioMinimoDiario: int

precioMaximoDelDia: int

ultimoCierre: int

montoTotalOperado: int

operacion: Operacion

empresa: Empresa

**Métodos**:

getUltimaOperacion()

getCantidadCompradaDiaria()

getVariacionDiaria()

getPrecioActualVenta()

getPrecioActualCompra()

getPrecioApertura()

getPrecioMinimoDelDia()

getPrecioMaximoDelDia()

getUltimoCierre()

calcularVariacionDiaria()

calcularMontoTotalOperado()

conocerOperacion()

conocerEmpresa()

### Clase Moneda

**Atributos**:

nombre: String

descripcion: String

paisEnQueOpera: Pais

**Métodos**:

getNombre()

conocerPais()

### Clase Pais

**Atributos**:

nombre: String

descripcion: String

**Métodos**:

getNombre()

### Clase Empresa

**Atributos**:

nombre: String

descripcion: String

symbol: String

pais: Country

direccion: String

**Métodos**:

getNombre()

getSimbolo()

conocerPais()

### Clase Broker

**Atributos**:

nombre: String

comision: int

**Métodos**:

calcularComision()

### Clase Operacion

**Atributos**:

nombre: String

descripcion: String

**Métodos**:

getNombre()

***
2. Nombrar las clases, atributos y métodos en base a la nomenclatura acordada con el
equipo.

## Nomenclatura:
* **Clases**: Nombres en mayúscula inicial y concatenación de palabras con mayúscula inicial (CamelCase).
* **Atributos**: Nombres en minúscula inicial, usando camelCase.
* **Métodos**: Nombres en minúscula inicial, usando camelCase.
* **Constantes**: Nombres en mayúscula con guiones bajos para separar palabras.

3. Identificar las relaciones entre clases.

4. Realizar el diagrama de clases mediante herramientas como draw.io, lucidchart,
creately, miro u otro.

![Diagrama de clases](https://github.com/ISPC-Vanguard-Systems/ARG-Broker/blob/main/media/diagramaDeClases.jpg)

5. Documentar el diseño especificando:
a. Un título significativo. Debe reflejar el propósito del sistema.
b. Una breve descripción que explique el contexto, objetivo y alcance del
diagrama.
c. Nomenclatura elegida para nombres de clases, atributos y métodos.
d. Comentarios y/o notas que se considere necesario para proporcionar
información adicional o explicar decisiones de diseño.