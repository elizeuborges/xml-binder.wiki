
> Dado o xml:

```xml
    <Carro>
        <Cor>$cor</Cor>
        <Placa>${placa}</Placa>
    </Carro>
```

> E a classe à ser associada

```java
public class Carro {
  private String cor = "Branco";
  private String placa = "XXX-6677";
}
```

> Fazemos o bind dos valores no xml:

```java
    File xml = ...
    XmlBinder binder = new XmlBinder(xml);
    
    Carro carro = new Carro();
    binder.bind(carro);
    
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