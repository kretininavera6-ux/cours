~~~
#define _CRT_SECURE_NO_WARNINGS
#define _USE_MATH_DEFINES
#include <stdio.h>
#include <locale.h>
#include <math.h>
#include <float.h>

const double F_UNDEF = DBL_MAX;   //признак того, что fx не определена 
double f(double x);
double factorial(int n);
double search_root(double a, double b, double epsilon, double y);
double derivative(double x);
void find_extremums(double a, double b, double step);

int main() {
    setlocale(LC_ALL, "RUS");
    int c;
    do {
        printf("\nМеню:\n");
        printf("1 - f(x) в точке\n");
        printf("2 - Таблица x  f(x)\n");
        printf("3 - Найти x: f(x) = Y\n");
        printf("4 - Производная в точке\n");
        printf("5 - Min/max на отрезке\n");
        printf("0 - Выход\n");
        printf("Выбор: ");
        scanf("%d", &c);

        switch (c) {
        case 1: {
            double x;
            printf("x = ");
            scanf("%lf", &x);
            double res = f(x);
            if (res == F_UNDEF)
                printf("f(%.2lf) не определена\n", x);
            else
                printf("f(%.2lf) = %.6lf\n", x, res);
            break;
        }
        case 2: {
            double start, end, step;
            printf("Начало: ");
            scanf("%lf", &start);
            printf("Конец: ");
            scanf("%lf", &end);
            printf("Шаг: ");
            scanf("%lf", &step);

            if (step == 0 || (start < end && step < 0) || (start > end && step > 0)) {
                printf("Некорректный шаг\n");
                break;
            }

            printf("\n   x        f(x)\n");
            for (double x = start; (step > 0 ? x <= end : x >= end); x += step) {
                double val = f(x);
                if (val == F_UNDEF) //функция в этой точке не определена и нужно вывести сообщение, а не число
                    printf("%6.2lf    не определена\n", x);
                else
                    printf("%6.2lf    %8.4lf\n", x, val);
            }
            break;
        }
        case 3: {
            double a, b, y, eps;
            printf("Интервал [a,b]: ");
            scanf("%lf %lf", &a, &b);
            printf("Y = ");
            scanf("%lf", &y);
            printf("Точность: ");
            scanf("%lf", &eps);

            double root = search_root(a, b, eps, y);
            if (root == F_UNDEF)
                printf("Решение не найдено\n");
            else
                printf("x = %.6lf (f(x)=%.6lf)\n", root, f(root));
            break;
        }
        case 4: {
            double x;
            printf("x = ");
            scanf("%lf", &x);
            double df = derivative(x);
            if (df == F_UNDEF)
                printf("Производную вычислить нельзя\n");
            else
                printf("f'(%.2lf) = %.6lf\n", x, df);
            break;
        }
        case 5: {
            double a, b, step;
            printf("Отрезок [a,b]: ");
            scanf("%lf %lf", &a, &b);
            printf("Шаг: ");
            scanf("%lf", &step);

            if (a >= b || step <= 0) {
                printf("Некорректные данные\n");
                break;
            }
            find_extremums(a, b, step);
            break;
        }
        case 0:
            break;
        default:
            printf("Неверный выбор\n");
        }
    } while (c != 0);

    return 0;
}

double factorial(int n) {
    double r = 1;
    for (int i = 2; i <= n; i++) r *= i;
    return r;
}

double f(double x) {
    if (x < 1.0) {
        return x * exp(-x);
    }
    else if (x < 2.0) {
        double cos_x = cos(x);
        if (fabs(cos_x) < 1e-12) return F_UNDEF;
        return 1.0 / cos_x - 1.0;
    }
    else {
        double sum = 0;
        for (int n = 0; n <= 5; n++) {
            sum += pow(-1.0, n) * pow(x, 2 * n + 1) / factorial(2 * n + 1);
        }
        return sum;
    }
}

double search_root(double a, double b, double eps, double y) {
    if (eps <= 0 || a >= b) return F_UNDEF;

    double fa = f(a);
    double fb = f(b);
    if (fa == F_UNDEF || fb == F_UNDEF) return F_UNDEF;

    fa -= y;
    fb -= y;

    if (fa * fb > 0) return F_UNDEF;

    for (int i = 0; i < 1000; i++) {
        double m = (a + b) / 2;
        double fm_raw = f(m);
        if (fm_raw == F_UNDEF) return F_UNDEF;

        double fm = fm_raw - y;

        if (fabs(b - a) < eps) return m;

        if (fa * fm <= 0) {
            b = m;
            fb = fm;
        }
        else {
            a = m;
            fa = fm;
        }
    }
    return (a + b) / 2;
}
double derivative(double x) {
    double h = 1e-6;
    double f1 = f(x + h);
    double f2 = f(x - h);

    if (f1 == F_UNDEF || f2 == F_UNDEF) return F_UNDEF;
    return (f1 - f2) / (2 * h);
}
void find_extremums(double a, double b, double step) {
    double min_x = a, max_x = a;
    double min_val, max_val;
    //Находим первую точку, где функция определена 
    double start_val = f(a);
    int found_start = 0;
    (void)start_val; // чтобы параметр не считался неиспользованным
    for (double x = a; x <= b && !found_start; x += step) {
        double val = f(x);
        if (val != F_UNDEF) {
            min_val = max_val = val;
            min_x = max_x = x;
            found_start = 1;
            break;
        }
    }
    if (!found_start) {
        printf("Нет точек, где функция определена\n");
        return;
    }
    // Сканирование
    for (double x = a; x <= b; x += step) {
        double val = f(x);
        if (val == F_UNDEF) continue;

        if (val < min_val) {
            min_val = val;
            min_x = x;
        }
        if (val > max_val) {
            max_val = val;
            max_x = x;
        }
    }
    printf("Минимум: f(%.4lf) = %.4lf\n", min_x, min_val);
    printf("Максимум: f(%.4lf) = %.4lf\n", max_x, max_val);
}
