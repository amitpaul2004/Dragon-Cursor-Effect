
#include <stdio.h>

struct Process {
    int pid, at, bt, remaining;
    int ct, tat, wt;
};

int main() {
    int n, tq, time = 0, completed = 0;
    float avgWT = 0, avgTAT = 0;

    printf("Enter number of processes: ");
    scanf("%d", &n);

    struct Process p[n];
    int queue[n + 1];
    int front = 0, rear = 0;
    int added[n];

    for (int i = 0; i < n; i++) {
        p[i].pid = i + 1;

        printf("Enter Arrival Time and Burst Time of P%d: ", i + 1);
        scanf("%d %d", &p[i].at, &p[i].bt);

        p[i].remaining = p[i].bt;
        added[i] = 0;
    }

    printf("Enter Time Quantum: ");
    scanf("%d", &tq);

    if (tq <= 0) {
        printf("Invalid Time Quantum\n");
        return 0;
    }

    while (completed < n) {

        for (int i = 0; i < n; i++) {
            if (!added[i] && p[i].at <= time) {
                queue[rear] = i;
                rear = (rear + 1) % (n + 1);
                added[i] = 1;
            }
        }

        if (front == rear) {
            time++;
            continue;
        }

        int i = queue[front];
        front = (front + 1) % (n + 1);

        if (p[i].remaining > tq) {
            time += tq;
            p[i].remaining -= tq;
        } else {
            time += p[i].remaining;
            p[i].remaining = 0;

            p[i].ct = time;
            p[i].tat = p[i].ct - p[i].at;
            p[i].wt = p[i].tat - p[i].bt;

            completed++;
        }

        for (int j = 0; j < n; j++) {
            if (!added[j] && p[j].at <= time) {
                queue[rear] = j;
                rear = (rear + 1) % (n + 1);
                added[j] = 1;
            }
        }

        if (p[i].remaining > 0) {
            queue[rear] = i;
            rear = (rear + 1) % (n + 1);
        }
    }

    printf("\nPID\tAT\tBT\tCT\tTAT\tWT\n");

    for (int i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n",
        p[i].pid, p[i].at, p[i].bt,
        p[i].ct, p[i].tat, p[i].wt);

        avgWT += p[i].wt;
        avgTAT += p[i].tat;
    }

    printf("\nAverage Waiting Time = %.2f", avgWT / n);
    printf("\nAverage Turnaround Time = %.2f\n", avgTAT / n);

    return 0;
}


