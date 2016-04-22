> Dado o xml:

```xml
    <RootTag>
        <TagFixa>Valor Fixo</TagFixa>
        <Tag>${alias.umMetodoQualquer()}</Tag>
    </RootTag>
```
> E a classe com o método à qual se deseja invocar:

```java
public class ClasseComMetodo {
    
    public String umMetodoQualquer(){
       return "Valor Retornado Pelo Método";
    }
}
```

> Fazemos o bind dos valores no xml:

```java
    File xml = ...
    XmlBinder binder = new XmlBinder(xml);
    ClasseComMetodo objeto = new ClasseComMetodo();
    binder.bind("alias", objeto);
    
    String xmlMontado = binder.getXml();
    System.out.println(xmlMontado);
```

> Teremos a saída:

```xml
    <RootTag>
        <TagFixa>Valor Fixo</TagFixa>
        <Tag>Valor Retornado Pelo Método</Tag>
    </RootTag> 
```