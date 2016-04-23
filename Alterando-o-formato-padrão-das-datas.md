> Dado o xml:

```xml
    <RootTag>
       <Data>$data</Data>
    </RootTag>
```

> Setamos o formato que a data deverá ser exibida: 

```java
    File xml = ...
    XmlBinder binder = new XmlBinder(xml);

    Configuracoes configuracoes = binder.getConfiguracoes();
    configuracoes.setDefaultDataPattern("dd-MM-yyyy HH:mm");
    
    Date data = new Date(1990, 10, 1, 12, 15);
    binder.bind("data", data);
    
    String xmlMontado = binder.getXml();
    System.out.println(xmlMontado);
```

> Obteremos o seguinte resultado: 

```xml
    <RootTag>
       <Data>01-10-1990 12:15</Data>
    </RootTag>
```