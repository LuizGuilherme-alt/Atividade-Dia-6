*Primeiro Codigo*
-Scanner scanner = new Scanner(System.in);
      
        System.out.print("Digite o tamanho do vetor: ");
        int n = scanner.nextInt();
        int[] X = new int[n];
        int[] Y = new int[n];
        
        System.out.println("Digite os " + n + " elementos do vetor:");
        for (int i = 0; i < n; i++) {
            X[i] = scanner.nextInt();
        }
        /
        for (int i = 0; i < n; i++) {
            Y[i] = X[n - 1 - i];
        }
    
        System.out.println("Vetor invertido:");
        for (int i = 0; i < n; i++) {
            System.out.print(Y[i] + " ");
        }

     *Segundo Codigo*
     - public static boolean existe(int[] vetor, int tamanho, int valor) {
        for (int i = 0; i < tamanho; i++) {
            if (vetor[i] == valor) {
                return true;
            }
        }
        return false;
    }

    public static void main(String[] args) {
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Digite o valor de n: ");
            int n = sc.nextInt();
            
            int[] x = new int[n];
            int[] y = new int[n];
            int[] z = new int[2 * n]; // tamanho máximo possível
            
            int tamanhoZ = 0;
            
            // Leitura do vetor X
            System.out.println("Digite os elementos do vetor X:");
            for (int i = 0; i < n; i++) {
                x[i] = sc.nextInt();
                
                if (!existe(z, tamanhoZ, x[i])) {
                    z[tamanhoZ] = x[i];
                    tamanhoZ++;
                }
            }
            
          
            System.out.println("Digite os elementos do vetor Y:");
            for (int i = 0; i < n; i++) {
                y[i] = sc.nextInt();
                
                if (!existe(z, tamanhoZ, y[i])) {
                    z[tamanhoZ] = y[i];
                    tamanhoZ++;
                }
            }
            
          
            System.out.println("Vetor união (Z):");
            for (int i = 0; i < tamanhoZ; i++) {
                System.out.print(z[i] + " ");
            }
        }
    }
}
