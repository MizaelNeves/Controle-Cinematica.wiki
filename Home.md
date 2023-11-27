**Wiki do Controle de Robô Manipulador:**

1. **configurarMotores()**
   - *Descrição:* Configura os motores de passo com velocidade máxima e aceleração.
   - *Uso:* `configurarMotores();`

2. **homing()**
   - *Descrição:* Realiza o procedimento de homing para os motores de passo.
   - *Uso:* `homing();`

3. **homingStepper(AccelStepper *motor, int limitSwitch, long homePosition)**
   - *Descrição:* Realiza o procedimento de homing para um motor de passo específico.
   - *Parâmetros:*
     - `motor`: Ponteiro para o objeto AccelStepper do motor.
     - `limitSwitch`: Pino do sensor de fim de curso associado ao motor.
     - `homePosition`: Posição de homing para o motor.
   - *Uso:* `homingStepper(&motor1, limitSwitchX, -21000);`

4. **processarComandoD(String comando)**
   - *Descrição:* Processa comandos de movimento absoluto (cinemática direta).
   - *Parâmetros:*
     - `comando`: Comando recebido pela porta serial.
   - *Uso:* `processarComandoD("D T1:xx T2:yy T3:zz");`

5. **cinematicaDireta(float t1, float t2, float t3)**
   - *Descrição:* Calcula a cinemática direta e movimenta os motores de passo para uma posição absoluta.
   - *Parâmetros:*
     - `t1`: Ângulo da junta 1.
     - `t2`: Ângulo da junta 2.
     - `t3`: Ângulo da junta 3.
   - *Uso:* `cinematicaDireta(30, 45, 60);`

6. **processarComandoI(String comando)**
   - *Descrição:* Processa comandos de movimento relativo (cinemática inversa).
   - *Parâmetros:*
     - `comando`: Comando recebido pela porta serial.
   - *Uso:* `processarComandoI("I Xnn Ynn Znn");`

7. **cinematicaInversa(float X, float Y, float Z)**
   - *Descrição:* Calcula a cinemática inversa e movimenta os motores de passo para uma posição relativa.
   - *Parâmetros:*
     - `X`: Posição em X.
     - `Y`: Posição em Y.
     - `Z`: Posição em Z.
   - *Uso:* `cinematicaInversa(100, -50, 200);`

8. **processarSimulacaoAutomatica()**
   - *Descrição:* Inicia a simulação automática percorrendo várias posições.
   - *Uso:* `processarSimulacaoAutomatica();`

9. **processarSimulacaoManual()**
   - *Descrição:* Inicia a simulação manual permitindo o controle do usuário.
   - *Uso:* `processarSimulacaoManual();`

10. **simulacao(int posicao)**
    - *Descrição:* Simula uma posição específica do robô.
    - *Parâmetros:*
      - `posicao`: Número da posição a ser simulada.
    - *Retorno:* `true` se a simulação deve ser encerrada, `false` caso contrário.
    - *Uso:* `simulacao(2);`

11. **validaAngulos(float anguloT1, float anguloT2, float anguloT3)**
    - *Descrição:* Verifica se os ângulos estão dentro dos limites estabelecidos.
    - *Parâmetros:*
      - `anguloT1`: Ângulo da junta 1.
      - `anguloT2`: Ângulo da junta 2.
      - `anguloT3`: Ângulo da junta 3.
    - *Retorno:* `true` se os ângulos são válidos, `false` caso contrário.
    - *Uso:* `validaAngulos(30, 45, 60);`

12. **movimentaMotor(long passosTheta1, long passosTheta2, long passosTheta3)**
    - *Descrição:* Move os motores de passo para posições específicas.
    - *Parâmetros:*
      - `passosTheta1`: Número de passos para a junta 1.
      - `passosTheta2`: Número de passos para a junta 2.
      - `passosTheta3`: Número de passos para a junta 3.
    - *Uso:* `movimentaMotor(1000, 2000, 1500);`

13. **AnguloIncrementalTheta1()**
    - *Descrição:* Verifica o quadrante e ajusta o ângulo incremental de Theta1.
    - *Uso:* `AnguloIncrementalTheta1();`

14. **anguloIncrementalTheta2()**
    - *Descrição:* Ajusta o ângulo incremental de Theta2.
    - *Uso:* `anguloIncrementalTheta2();`

15. **anguloIncrementalTheta3()**
    - *Descrição:* Ajusta o ângulo incremental de Theta3.
    - *Uso:* `anguloIncrementalTheta3();`