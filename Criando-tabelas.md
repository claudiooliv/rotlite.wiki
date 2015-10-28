Criar tabelas com a RotLite é extremamente fácil. Você precisa somente criar as classes correspondentes às tabelas que deseja, e... só.

Mas há alguns detalhes à ser levados em consideração. Suas classes deverão estender a classe RotLiteObject e possuir um método construtor padrão de qualquer tabela da RotLite.

## Criando uma tabela

Para exemplificar o que foi dito, criaremos uma classe chamada Usuarios:

```
#!java

    public class Usuarios extends RotLiteObject {

        public Usuarios(Context context) {
            super(context, Usuarios.class);
        }

    }
```