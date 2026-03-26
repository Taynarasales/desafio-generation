programa {
  funcao inicio() {
    inteiro v[10] = {2,5,1,3,4,9,7,8,10,6}, i, j, a
    
    para (i = 0; i < 10; i++) {
      para (j = 0; j < 9; j++) {
        se (v[j] < v[j+1]) {
          a = v[j]
          v[j] = v[j+1]
          v[j+1] = a
        }
      }
    }

    para (i = 0; i < 10; i++) { escreva(v[i], " ") }
  }
}

exercicio2 

programa {
  funcao inicio() {
    inteiro v[10], i, s = 0, m

    
    para (i = 0; i < 10; i++) {
      escreva("Valor ", i+1, ": ")
      leia(v[i])
      s = s + v[i]
    }

    escreva("\nElementos nos índices ímpares: ")
    para (i = 1; i < 10; i = i + 2) {
      escreva(v[i], " ")
    }

    escreva("\nElementos pares: ")
    para (i = 0; i < 10; i++) {
      se (v[i] % 2 == 0) {
        escreva(v[i], " ")
      }
    }

    m = s / 10
    escreva("\nSoma: ", s)
    escreva("\nMédia: ", m)
  }
}
