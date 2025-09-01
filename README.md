## MPPT - by FLN

## Funcionamento

#### vEntrada + cEntrada
    Calcular a potência de entrada do circuito.
    Mostrar o dado no display.
    Fórmula: 
        Potência // p = vEntrada * cEntrada
#### cSaída
    Corrente de saída, o que vai para as baterias.
    Mostrar o dado no display.
    Corrente de saída // cs = resistorShunt / cSaída
#### vBat
    Calcular a voltagem das baterias.
    Configuração para saber que tipo de banco de baterias está sendo utilizado. 
        Essa configuração deve me fornecer o valor de tensão que eu preciso na saída do MPPT, que pode variar entre: 12v, 24v, 36v, 48v.
            - Voltagem das Baterias
                - 12v, 24v, 36v, 48v.
            - Tensão de Carga
                - 0..2.4, 0..4.8, 0..7.2, 0..9.6 
    Mostrar no Display
#### temp
    Monitorar a temperatura de aquecimento por um sensor ntc com resistor em série para formar um divisor resistivo.
    Configuração para temperatura limite de proteção. (Fixa, sem acesso por interface)
    Mostrar no Display.

#### ligaBuck
    A chave geral para utilizar o BUCK, seria a chave de emergência.
        Com ela ativa eu posso operar a lógica do BUCK.
#### habilitaBuck + pwmBuck
    Sempre que o habilitaBuck a lógica do MPPT começa a trabalhar com os valores do pwmBuck. ( Sem o habilitaBuck o chip não vai operar )
    pwmBuck não pode: 
        - Ser menor que 0%
        - Chegar a 100% por causa do bootstrap do chip. (limitar em 99%, considerando os 99% como máximo)
        - Frequência não pode ser diferente de 39Khz

#### ligaCooler
    Com base na temp essa saída deve ser acionada e controlada. 
    A saída receberá a tensão conforme o aquecimento (temp)… quanto mais quente mais tensão. (PWM)
    Uma configuração para definir a voltagem inicial para enviar tensão a essa saída. (cooler precisa de uma tensão mínima para funcionamento)
    Uma rotina de checar o funcionamento do cooler. 
        Quan do ligar o MPPT na energia, ele pode acionar o cooler no máximo e verificar se a temperatura diminui.
#### sda + scl
    Pinos de comunicação I2c.
    Display I2c.


## Pinos

#### Entradas Analógicas
    - 19 (ADC6) 				- vEntrada
        - Tensão de entrada. (A tensão que será fornecida pelas placas solares.
    - 23 (ADC0 | PC0 | PCINT8) 		- cSaída
        - Medir a corrente de saída.
    - 24 (ADC1 | PC1 | PCINT9) 		- cEntrada
        - Medir a corrente de entrada.
    - 25 (ADC2 | PC2 | PCINT10) 		- vBat
        - Medir a saída. (No caso o que vai para a bateria)
    - 26 (ADC3 | PC3 | PCINT11) 		- temp
        - Medir a temperatura do decipador.

#### Saídas Digitais
    - 2 (PD4 | PCINT20 | XCKT0) 		- ligaBuck
        - Chave geral para ponte Buck.
    - 9 (PD5 | PCINT21 | OC0B | T1)	- pwmBuck
        - Controlar a tensão/potência de saída do Buck.
    - 10 (PD6 | PCINT22 | OC0A | AIN0) 	- habilitaBuck
        - Aciona o Buck. (enable)
    - 11 (PD7 | PCINT23 | AIN1) 		- ligaCooler
        - Controle do cooler para refrigeramento.

#### Comunição
    - 27 (PC4 | ADC4 | SDA | PCINT12) - sda
        - Pino de comunicação I2c
    - 28 (PC5 | ADC5 | SCL | PCINT13) - scl
        - Pino de clock da comunicação i2c.
