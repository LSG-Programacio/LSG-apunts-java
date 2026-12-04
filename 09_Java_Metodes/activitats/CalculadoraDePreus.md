# Exercici 2: Preu final d'un producte

## Enunciat

Un mètode aplicarDescompte que rebi un preu i un percentatge de descompte i retorni el preu amb el descompte aplicat.
Un mètode afegirIVA que rebi un preu i retorni el preu amb el 21% d'IVA.
Un programa principal que demani el preu i el descompte, cridi els dos mètodes i mostri el preu final.

### Exemple de sortida

```
Preu: 100
Descompte (%): 20
Preu amb descompte: 80
Preu final amb IVA: 96.8
```

---

## Solució

```java

import java.util.Scanner;

public class Precio {
    public static void main(String[] args){

        Scanner sc = new Scanner(System.in);

        System.out.println("precio");
        double precio = sc.nextDouble();
        System.out.println("descuento");
        double descuento = sc.nextDouble();

        double precioConDescuento = aplicarDescompte(precio, descuento);

        // System.out.println("preu amb descompte" + precioConDescuento);
        // System.out.println("precio final con iva" +  afegirIVA(precioConDescuento));

        System.out.println("preu amb descompte" + aplicarDescompte(precio, descuento));
        System.out.println("precio final con iva" +  afegirIVA(aplicarDescompte(precio, descuento)));

    }

    static double aplicarDescompte(double precio, double porcentaje){
        return precio - precio * porcentaje / 100;
    }

    static double afegirIVA(double precio){
        // return precio + precio * 0.21;
        // return precio * 1.21;
        return aplicarDescompte(precio, -21);
    }

}


```