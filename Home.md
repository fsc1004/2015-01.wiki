# Wiki - Curso FSC1004 de 2015-01
---

**Atividade para estudo** - *Não é para entregar, é para estudar para a prova.*

Dado o seguinte código em Fortran que calcula a área de um círculo:

```fortran
! Este programa lê um valor real para o raio (r) e imprime
! a área do círculo de raio r
program circulo
implicit none
real, parameter :: pi = 3.14159

print *, 'Digite um valor para o raio (r) do circulo: '
read *, r
area = pi * r ** 2

print*, 'Area: ', area
enddo program circulo
```

Construa um novo programa, utilizando a estrutura de repetição `DO...ENDDO` que repita 10 vezes, a partir de um raio lido pelo teclado, o cálculo do valor da Área e do valor do Volume de uma esfera com raio variando de 0.01 cm a cada uma dessas 10 iterações (laço).

Resultados: **Para um raio digitado r = 1.0**

| Raio  | Área  | Volume  |
|---|---|---|
|   1.00999999     |   12.5663710     |   4.18879032     |                                                                                                                
|   1.01999998     |   12.8189554     |   4.31571484     |                                                                                                                
|   1.02999997     |   13.0740509     |   4.44517756     |                                                                                                                
|   1.03999996     |   13.3316622     |   4.57720423     |                                                                                                                
|   1.04999995     |   13.5917864     |   4.71181870     |                                                                                                                
|   1.05999994     |   13.8544216     |   4.84904766     |                                                                                                                
|   1.06999993     |   14.1195726     |   4.98891544     |                                                                                                                
|   1.07999992     |   14.3872366     |   5.13144684     |                                                                                                                
|   1.08999991     |   14.6574135     |   5.27666855     |                                                                                                                
|   1.09999990     |   14.9301033     |   5.42460394     | 

---
*Obs: Esses resultados são apenas para você comparar com os seus [caso o valor raio (r) dado seja 1.0] para ter certeza
de que seu programa está efetuando os cálculos da maneira correta.*


