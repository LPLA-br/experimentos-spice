# Repositórios de circuitos - NGSPICE

Utilizando ngspice na linha de comando para executar simulação
de circuitos analógicos simples.

# COMPONENTES - BÁSICO

```
Node = fio ou ligação intercomponente
Device = Componente eletrónico
```

```
* = número Natural ou 7caracteres

Fonte elétrica Vin GND
V* Vin GND (DC|AC) TENSÂO

Resistor
R* + - RESISTÊNCIA

Diodo (user defined)
D* + - MODELO_NOME ...

Capacitor (genérico)
C* CAPACITÂNCIA MODELO_NOME ...

Bipolar Junção
Q* nc nb ne ...

Junction Field
J* nd ng ns MODELO_NOME ...

MESFET
Z* ND NG NS MODELO_NOME ...

MOSFET
M* nd ng nb MODELO_NOME ...
```

# CLI

```
$ ngspice circuito.cir

--> tran <tstep_ms> <tstop_ms>
--> run
--> display all
--> print V(NOME_COMPONENTE)
--> print I(NOME_NÓ_LIGADOR_COMPONENTES)
--> plot NOME_NÓ OU NOME_COMPONENTE OU all

```

```
--> pulse
* DESCRIÇÃO DE PULSO ELÉTRICO
* Vname <node1> <node2> PULSE(V1 V2 Td Tr Tf Tw Tp)
*   V1: Initial voltage (e.g., 10V)
*   V2: Pulsed voltage (e.g., 0V to cut the tension)
*   Td: Delay time (when the cut begins)
*   Tr: Rise time (how fast it drops)
*   Tf: Fall time (how fast it drops)
*   Tw: Pulse width (how long it stays at V2)
*   Tp: Period (not relevant for a single cut)
```

