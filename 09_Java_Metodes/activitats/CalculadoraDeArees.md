# Exercici 1: Àrea d'un rectangle

## Enunciat

Un mètode calcularArea que rebi la base i l'altura d'un rectangle i retorni l'àrea.
Un mètode esQuadrat que rebi la base i l'altura i retorni si és un quadrat (cert/fals).
Un programa principal que demani la base i l'altura a l'usuari, cridi els dos mètodes i mostri els resultats.

## Exemple de sortida

```
Base: 4
Altura: 4
Àrea: 16
És un quadrat
```

--- 

## Solució

```java
import java.util.Scanner;

public class Area {
    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);

        System.out.println("base");
        int base = sc.nextInt();
        System.out.println("altura");
        int altura = sc.nextInt();

        System.out.println("Area: " + calcularArea(base, altura));

        if (esQuadrat(base, altura)){
            System.out.println("Es quadrat");
        }
        else{
            System.out.println("NO es quadrat");
        }


    }

    static public int calcularArea(int valor1, int valor2){
        return valor1 * valor2;
    }

    static public boolean esQuadrat(int base, int altura){
//        if (base == altura){
//            return true;
//        }
//        else{
//            return false;
//        }

        return base == altura;
    }


}

```