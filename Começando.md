Antes de iniciar o desenvolvimento da sua aplicação com a RotLite, é necessário configurá-la. A primeira coisa à ser feita é importar a biblioteca através do *build.gradle*:

(aguardando atualização da lib)

### Alterando o AndroidManifest.xml

Para funcionar a RotLite necessita que duas tag's sejam inseridas no AndroidManifest.xml do seu projeto:

[source,xml]
----
<application>
    <meta-data
        android:name="rotlite_dbname"
        android:value="nome_do_seu_banco" />

        <meta-data
            android:name="rotlite_server"
            android:value="http://endereco-do-webservice.com/" />
</application>
----