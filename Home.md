Welcome to the SIM-800L wiki!

Para a utilização do SIM800L com o Arduino foi necessario o uso de uma fonte ajustavel (BUCK LM2596) para obter uma tensão de 3.7 a 4.2V (tensão usada 4.0), o dispositivo
foi testado na cidade de Canoinhas-SC, a partir do comando AT+COPS=? foi possivel verificar a lista de redes disponiveis para utilização, sendo a escolhida rede da TIM BRASIL,
para verificar se o CHIP inserido esta registrado deve se verificar se no comando AT+CREG? retorna 1, caso o chip não seja registrado ele retornara outro valor, em caso do chip
não possuir rede não será registrado.
