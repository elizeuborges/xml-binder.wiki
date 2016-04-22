### Associando valores primitivos ao xml

> Dado o xml:

```xml
    <Carro>
        <Cor>$cor</Cor>
        <Placa>${placa}</Placa>
    </Carro>
```

> Fazemos o bind dos valores no xml:

```java
    File xml = ...
    XmlBinder binder = new XmlBinder(xml);
    binder.bind("cor", "Branco");
    binder.bind("placa", "XXX-6677");
    
    String xmlMontado = binder.getXml();
    System.out.println(xmlMontado);
```

> Teremos a saída:

```xml
    <Carro>
        <Cor>Branco</Cor>
        <Placa>XXX-6677</Placa>
    </Carro> 
```