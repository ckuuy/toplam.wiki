import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        int k, toplam=0;

        Scanner input = new Scanner(System.in);
        do {
            System.out.print("Bir Sayı Giriniz: ");
            k = input.nextInt();
            if (k % 4 == 0) {
                toplam = toplam + k;

            }
        }
        while(k % 2 == 0);
        System.out.println(toplam);





    }
}