import java.util.concurrent.Semaphore;

// PART C- Includes utility class with loop for calculating sum
class Calc {
    public static int getSum(int n) {
        int sum=0; for (int i=0; i<=n; i++) sum+=i; return sum;
    }
}

public class ThreadSync {
    // Shared global variables 
    static int A1,A2,A3,B1,B2,B3;

    // Part (b): Semaphores initialized to 0 for strict sequencing
    static Semaphore a1 = new Semaphore(0);
    static Semaphore a2 = new Semaphore(0);
    static Semaphore a3 = new Semaphore(0);
    static Semaphore a4 = new Semaphore(0);
    
    // Semaphore to control loop iterations perfectly
    static Semaphore sem = new Semaphore(0);

    public static void main(String[] args) throws Exception {
        // Part (d): High number of iterations for verification
        int iters = 10000; 
        System.out.println("Starting verification !");

        // Thread A logic
        Thread threadA = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    for (int i = 0; i < iters; i++) {
                        // FuncA1 execution
                        A1 = Calc.getSum(500);
                        a1.release(); // Signal Thread B

                        // FuncA2 execution (waits for B2)
                        a2.acquire();
                        A2 = B2 + Calc.getSum(300);
                        a3.release(); // Signal Thread B

                        // FuncA3 execution (waits for B3)
                        a4.acquire();
                        A3 = B3 + Calc.getSum(400);

                        // Sync step at the end of the iteration loop
                        sem.acquire();
                    }
                } catch (InterruptedException e) {
                    System.out.println("Thread A was interrupted");
                }
            }
        });

        // Thread B logic
        Thread threadB = new Thread(new Runnable() {
            @Override
            public void run() {
                try {
                    for (int i = 0; i < iters; i++) {
                        // FuncB1 execution (independent)
                        B1 = Calc.getSum(250);

                        // FuncB2 execution (waits for A1)
                        a1.acquire();
                        B2 = A1 + Calc.getSum(200);
                        a2.release(); // Signal Thread A

                        // FuncB3 execution (waits for A2)
                        a3.acquire();
                        B3 = A2 + Calc.getSum(400);
                        a4.release(); // Signal Thread A

                        // Inform Thread A that this loop iteration is done
                        sem.release();
                    }
                } catch (InterruptedException e) {
                    System.out.println("Thread B was interrupted");
                }
            }
        });

        // Starts both tasks
        threadA.start();
        threadB.start();

        // Wait for both tasks to complete all iterations
        threadA.join();
        threadB.join();
        

        // Display results and verify against hand calculations
        System.out.println("\n___Final Results____");
        System.out.println("A1: " + A1);
        System.out.println("B1: " + B1);
        System.out.println("B2: " + B2);
        System.out.println("A2: " + A2);
        System.out.println("B3: " + B3);
        System.out.println("A3: " + A3);
    }
}
