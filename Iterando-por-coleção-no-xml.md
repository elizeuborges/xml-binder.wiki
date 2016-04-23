
> Dado o xml:

```xml
    <Carros>
        <% carros.each {
            print   "<Carro>"
            print       "<Cor>${it.cor}</Cor>"
            print       "<Placa>${it.placa}</Placa>"
            print   "</Carro>"
        }
        %>
    </Carros>
```

> E a classe à ser associada

```java
public class Carro {
  
  private String cor;
  private String placa;
  .
  setters
  .
}
```

> Fazemos o bind dos valores no xml:

```java
    Carro carro1 = new Carro();
    carro1.setCor("Branco");
    carro1.setPlaca("XXX-9988");
    
    Carro carro2 = new Carro();
    carro2.setCor("Vermelho");
    carro2.setPlaca("YYY-8899");
    
    File xml = ...
    XmlBinder binder = new XmlBinder(xml);
    
    binder.bind("carros", Array.asList(carro1, carro2));
    
    String xmlMontado = binder.getXml();
    System.out.println(xmlMontado);
```

> Teremos a saída:

```xml
    <Carros>
        <Carro>
            <Cor>Branco</Cor>
            <Placa>XXX-9988</Placa>
        </Carro>
        <Carro>
           <Cor>Vermelho</Cor>
           <Placa>YYY-8899</Placa>
        </Carro>
    </Carros>
```