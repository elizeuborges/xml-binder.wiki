### Métodos estáticos podem ser invocados de duas maneiras:

> Passando o nome completo da classe:
```xml
    <RootTag>
        <TagFixa>Valor Fixo</TagFixa>
        <Tag>${br.com.xxx.ClasseUtilitaria.umMetodoEstatico()}</Tag>
    </RootTag>
```
> Utilizando import 
```xml
    <% import static br.com.xxx.ClasseUtilitaria.*&nbsp;%>
    <RootTag>
        <TagFixa>Valor Fixo</TagFixa>
        <Tag>${umMetodoEstatico()}</Tag>
    </RootTag>
```