Após inserirmos dados em nosso banco, nada mais comum que querermos recuperar estes dados e fazer o que bem entendermos com eles. Para executar a tarefa de consultar os dados do banco existe a *RotLiteQuery*.

## Consultando o banco

Para começar, vamos recuperar todos os usuários do nosso banco:

[source,java]
----
    RotLiteQuery<Usuarios> findUsers = new RotLiteQuery(getApplicationContext, Usuarios.class);
    findUsers.findInBackground(new RotLiteCallback<Usuarios>() {
        @Override
        public void done(List<Usuarios> list) {
            Log.v("RotLite", "Total de usuários encontrados: " + list.size());
            for (Usuarios user : list) {
                Log.v("RotLite", "Usuario: " + user.jsonString());
            }
        }

        @Override
        public void error(RotLiteException e) {
            e.printStackTrace();
        }
    });
----

O método *findInBackground(...)* será executado em segundo plano, permitindo que sua aplicação continue funcionando perfeitamente enquanto a RotLite trabalha para trazer os registros que você requisitou.

Você pode também utilizar o método *find(...)* que retornará seus registros assim que forem solicitados, porém, numa consulta onde muitos registros podem ser retornados há grandes possibilidades de travar a UI da aplicação:

[source,java]
----
    RotLiteQuery<Usuarios> findUsers = new RotLiteQuery(getApplicationContext, Usuarios.class);
    
    try {
        List usuarios = findUsers.find();
        Log.v(TAG, "Usuarios cadastrados: " + usuarios.size());
    } catch (RotLiteException e) {
        e.printStackTrace();
    }
----

