// KAREZ-26 : Water for the Quetta Valley
// Introduction to Computer Programming - Assignment 3 (CLO 2)
// NUST Balochistan Campus (NBC), Quetta
#include <iostream>
#include <iomanip>
using namespace std;

// ---------------------------------------------------------------
// Global constants only (no global variables)
// ---------------------------------------------------------------
const char NAME[] = "ELLYIA ALAM";   // <-- write your full name here
const char CMSTXT[] = "593254";
const long long MOD = 1000000007LL;
const int MAXM = 20;            // largest number of mohallas
const int MAXR = 20;            // largest number of map rows
const int MAXC = 24;            // largest number of map columns
const int MAXP = 12;            // largest number of reservoirs
const int MAXS = MAXR * MAXC;   // largest number of sinks
const int MAXW = 40;            // largest number of words in a line
const int WLEN = 22;            // length of one word buffer
const int iN = 0, iPCT = 1, iVAR = 2, iM = 3, iQ = 4, iR = 5, iC = 6;
const int iSM = 7, iDIR = 8, iKW = 9, iKB = 10, iNR = 11, iK = 12;
const char PNAME[13][4] = {"N", "PCT", "VAR", "M", "Q", "R", "C", "SM", "DIR", "KW", "KB", "NR", "K"};
const char TL[5] = {'?', 'H', 'S', 'R', 'F'};
const int SLO[5] = {0, 50, 200, 300, 5};
const int SHI[5] = {0, 400, 1500, 6000, 60};
const int LPU[5] = {0, 120, 20, 75, 3000};
const char DIRS[8][5] = {"NESW", "ESWN", "SWNE", "WNES", "NWSE", "WSEN", "SENW", "ENWS"};
const char CMDS[15][10] = {"ID", "PARAMS", "PEOPLE", "SHARE", "TANKER", "MAP", "PIPES", "REPORT",
                           "FIND", "TESTMAP", "TESTPIPES", "ALL", "SIGN", "HELP", "QUIT"};

// ---------------------------------------------------------------
// Own text functions (no library string functions)
// ---------------------------------------------------------------

// Returns the number of characters in text s.
int myLen(const char s[]) {
    int n = 0;
    while (s[n] != '\0') n++;
    return n;
}

// Compares two texts: returns -1 if a<b, 0 if equal, 1 if a>b.
int myCmp(const char a[], const char b[]) {
    int i = 0;
    while (a[i] != '\0' && a[i] == b[i]) i++;
    if (a[i] == b[i]) return 0;
    return (a[i] < b[i]) ? -1 : 1;
}

// Copies text s into d (d must be big enough).
void myCopy(char d[], const char s[]) {
    int i = 0;
    while (s[i] != '\0') {
        d[i] = s[i];
        i++;
    }
    d[i] = '\0';
}

// Changes every small letter of s to a capital letter.
void myUpper(char s[]) {
    for (int i = 0; s[i] != '\0'; i++)
        if (s[i] >= 'a' && s[i] <= 'z') s[i] = s[i] - 'a' + 'A';
}

// Tells if a character separates words (space, tab, CR, LF).
int isSep(char ch) {
    return ch == ' ' || ch == '\t' || ch == '\r' || ch == '\n';
}

// Splits line into words w (at most maxw, each cut to WLEN-1 chars); returns the word count.
int splitWords(const char line[], char w[][WLEN], int maxw) {
    int n = 0, i = 0;
    while (line[i] != '\0') {
        while (isSep(line[i])) i++;
        if (line[i] == '\0') break;
        int k = 0;
        while (line[i] != '\0' && !isSep(line[i])) {
            if (k < WLEN - 1 && n < maxw) { w[n][k] = line[i]; k++; }
            i++;
        }
        if (n < maxw) { w[n][k] = '\0'; n++; }
    }
    return n;
}

// Converts digits text to a number in val; returns 0 if fine, 1 if bad (not digits / over 9 digits).
int myToNum(const char s[], int &val) {
    int len = myLen(s);
    if (len == 0 || len > 9) return 1;
    val = 0;
    for (int i = 0; i < len; i++) {
        if (s[i] < '0' || s[i] > '9') return 1;
        val = val * 10 + (s[i] - '0');
    }
    return 0;
}

// ---------------------------------------------------------------
// Random numbers and signatures
// ---------------------------------------------------------------

// Moves the generator state one step and returns the new state.
long long nextRandom(long long &state) {
    state = (state * 48271) % 2147483647LL;
    return state;
}

// Gives a random whole number from lo to hi (both included).
int rnd(long long &state, int lo, int hi) {
    return lo + (int)(nextRandom(state) % (hi - lo + 1));
}

// Starts part p for this ID: sets state and does 10 warm-up draws.
void startPart(long long &state, int id, int p) {
    state = (long long)id * 10 + p;
    for (int i = 0; i < 10; i++) nextRandom(state);
}

// Adds number x (>= 0) into signature S.
void addSig(long long &S, long long x) {
    S = (S * 31 + x) % MOD;
}

// Own absolute value function.
int myAbs(int x) {
    return (x < 0) ? -x : x;
}

// ---------------------------------------------------------------
// Part 0 : personal data
// ---------------------------------------------------------------

// Computes the 13 personal parameters of an ID into par[0..12].
void computeParams(int id, int par[]) {
    par[iN] = 12 + id % 7;
    par[iPCT] = 40 + id % 31;
    par[iVAR] = id % 2;
    par[iM] = 10 + id % 6;
    par[iQ] = 12000 + 500 * (id % 13);
    par[iR] = 12 + id % 5;
    par[iC] = 16 + (id / 10) % 7;
    par[iSM] = 5 + (id / 100) % 3;
    par[iDIR] = id % 8;
    par[iKW] = 2 + (id / 1000) % 3;
    par[iKB] = 3 + (id / 10000) % 4;
    par[iNR] = 6 + (id / 7) % 3;
    par[iK] = 20 + id % 11;
}

// Part 0: prints the parameters (if show) and returns the P0 signature in sig.
void part0(int id, long long &sig, int show) {
    int par[13];
    computeParams(id, par);
    sig = 0;
    for (int i = 0; i < 13; i++) addSig(sig, par[i]);
    if (!show) return;
    cout << "===== PART 0: PERSONAL DATA =====" << endl;
    cout << "ID = " << id << endl;
    for (int i = 0; i < 13; i++)
        cout << setw(4) << PNAME[i] << " = " << par[i] << endl;
    cout << "P0 SIGNATURE = " << sig << endl;
}

// ---------------------------------------------------------------
// Part 1 : the people of the valley
// ---------------------------------------------------------------

// Turns the roll t (1..100) into a type number: H=1, S=2, R=3, F=4.
int typeFromRoll(int t) {
    if (t <= 8) return 1;
    if (t <= 20) return 2;
    if (t <= 40) return 4;
    return 3;
}

// Draws a code like KD-417 into code that is different from the first 'upto' codes in all.
void makeCode(long long &st, char code[], char all[][7], int upto) {
    int dup = 1;
    while (dup) {
        code[0] = (char)('A' + rnd(st, 0, 25));
        code[1] = (char)('A' + rnd(st, 0, 25));
        int num = rnd(st, 100, 999);
        code[2] = '-';
        code[3] = (char)('0' + num / 100);
        code[4] = (char)('0' + (num / 10) % 10);
        code[5] = (char)('0' + num % 10);
        code[6] = '\0';
        dup = 0;
        for (int k = 0; k < upto; k++)
            if (myCmp(code, all[k]) == 0) dup = 1;
    }
}

// Creates all N mohallas for this ID (type, size, code, location, demand).
void genMohallas(int id, int N, int mt[], int ms[], char mc[][7], int mlr[], int mlc[], long long md[]) {
    long long st;
    startPart(st, id, 1);
    for (int i = 0; i < N; i++) {
        int t = rnd(st, 1, 100);
        mt[i] = typeFromRoll(t);
        ms[i] = rnd(st, SLO[mt[i]], SHI[mt[i]]);
        makeCode(st, mc[i], mc, i);
        mlr[i] = rnd(st, 0, 99);
        mlc[i] = rnd(st, 0, 99);
        md[i] = (long long)ms[i] * LPU[mt[i]];
    }
}

// Adds up the demand of all mohallas.
long long totalDemand(int N, long long md[]) {
    long long D = 0;
    for (int i = 0; i < N; i++) D += md[i];
    return D;
}

// Prints the table of mohallas and the summary per type.
void printPeople(int N, int mt[], int ms[], char mc[][7], int mlr[], int mlc[], long long md[]) {
    cout << "No  Code    T  Size    Demand  Location" << endl;
    for (int i = 0; i < N; i++) {
        cout << setw(2) << i + 1 << "  " << mc[i] << "  " << TL[mt[i]] << "  " << setw(5) << ms[i]
             << "  " << setw(8) << md[i] << "  (" << mlr[i] << ", " << mlc[i] << ")" << endl;
    }
    for (int t = 1; t <= 4; t++) {
        int cnt = 0;
        long long sum = 0;
        for (int i = 0; i < N; i++)
            if (mt[i] == t) { cnt++; sum += md[i]; }
        cout << "Type " << TL[t] << ": " << cnt << " mohallas, total demand " << sum << endl;
    }
    cout << "Total demand D = " << totalDemand(N, md) << endl;
}

// Builds the P1 signature from all mohalla data.
long long sigPart1(int N, int mt[], int ms[], char mc[][7], int mlr[], int mlc[], long long md[]) {
    long long S = 0;
    for (int i = 0; i < N; i++) {
        addSig(S, mt[i]);
        addSig(S, ms[i]);
        for (int k = 0; k < 6; k++) addSig(S, (int)mc[i][k]);
        addSig(S, mlr[i]);
        addSig(S, mlc[i]);
        addSig(S, md[i]);
    }
    addSig(S, totalDemand(N, md));
    return S;
}

// Part 1: makes the mohallas, prints them (if show) and returns P1 signature.
void part1(int id, long long &sig, int show) {
    int par[13], mt[MAXM], ms[MAXM], mlr[MAXM], mlc[MAXM];
    char mc[MAXM][7];
    long long md[MAXM];
    computeParams(id, par);
    genMohallas(id, par[iN], mt, ms, mc, mlr, mlc, md);
    sig = sigPart1(par[iN], mt, ms, mc, mlr, mlc, md);
    if (!show) return;
    cout << "===== PART 1: THE PEOPLE OF THE VALLEY =====" << endl;
    printPeople(par[iN], mt, ms, mc, mlr, mlc, md);
    cout << "P1 SIGNATURE = " << sig << endl;
}

// ---------------------------------------------------------------
// Part 2 : sharing the water
// ---------------------------------------------------------------

// Tells if mohalla i is served before mohalla j in Policy A (type, then demand by var, then number).
int servedBefore(int i, int j, int mt[], long long md[], int var) {
    if (mt[i] != mt[j]) return mt[i] < mt[j];
    if (md[i] != md[j]) return (var == 0) ? (md[i] < md[j]) : (md[i] > md[j]);
    return i < j;
}

// Insertion sort of mohalla numbers into serving order ord (original arrays stay unchanged).
void sortOrder(int N, int ord[], int mt[], long long md[], int var) {
    for (int i = 0; i < N; i++) ord[i] = i;
    for (int i = 1; i < N; i++) {
        int key = ord[i];
        int j = i - 1;
        while (j >= 0 && servedBefore(key, ord[j], mt, md, var)) {
            ord[j + 1] = ord[j];
            j--;
        }
        ord[j + 1] = key;
    }
}

// Policy A: gives water in serving order, full demand while water lasts, then the rest.
void policyA(int N, int ord[], long long md[], long long V, long long a[]) {
    long long water = V;
    for (int i = 0; i < N; i++) a[i] = 0;
    for (int k = 0; k < N; k++) {
        int m = ord[k];
        if (water >= md[m]) {
            a[m] = md[m];
            water -= md[m];
        } else {
            a[m] = water;
            water = 0;
        }
    }
}

// Shares 'water' between the mohallas with inc[i]=1 in proportion to demand (largest remainder).
// Everybody else gets 0. Used by Policy B, Policy C and the basin supply of Part 6.
void shareProp(int N, long long md[], int inc[], long long water, long long out[]) {
    long long tot = 0, given = 0, rem[MAXM];
    int got[MAXM];
    for (int i = 0; i < N; i++) {
        out[i] = 0;
        got[i] = 0;
        rem[i] = 0;
        if (inc[i]) tot += md[i];
    }
    if (tot == 0) return;
    for (int i = 0; i < N; i++) {
        if (!inc[i]) continue;
        out[i] = water * md[i] / tot;
        rem[i] = water * md[i] % tot;
        given += out[i];
    }
    long long extra = water - given;
    while (extra > 0) {
        int best = -1;
        for (int i = 0; i < N; i++)
            if (inc[i] && !got[i] && (best == -1 || rem[i] > rem[best])) best = i;
        if (best == -1) break;
        out[best]++;
        got[best] = 1;
        extra--;
    }
}

// Policy C (my own): hospitals get their full demand first; the rest of the water is
// shared by the same percentage between all other mohallas (if hospitals alone are
// more than V, the hospitals share V by the same percentage).
void policyC(int N, int mt[], long long md[], long long V, long long a[]) {
    int isH[MAXM], rest[MAXM];
    long long hd = 0, tmp[MAXM];
    for (int i = 0; i < N; i++) {
        isH[i] = (mt[i] == 1);
        rest[i] = !isH[i];
        if (isH[i]) hd += md[i];
    }
    if (hd > V) {
        shareProp(N, md, isH, V, a);
        return;
    }
    shareProp(N, md, rest, V - hd, tmp);
    for (int i = 0; i < N; i++) a[i] = isH[i] ? md[i] : tmp[i];
}

// Measures of one policy: res[0]=FULL, res[1]=ZERO, res[2]=MIN%, res[3]=AVG%.
void measures(int N, long long md[], long long a[], long long res[]) {
    long long mn = 100000, sum = 0;
    res[0] = 0;
    res[1] = 0;
    for (int i = 0; i < N; i++) {
        long long pc = a[i] * 100 / md[i];
        if (a[i] == md[i]) res[0]++;
        if (a[i] == 0) res[1]++;
        if (pc < mn) mn = pc;
        sum += pc;
    }
    res[2] = mn;
    res[3] = sum / N;
}

// Copies the demands and sorts the copy from small to large (insertion sort).
void sortDemands(int N, long long md[], long long sd[]) {
    for (int i = 0; i < N; i++) sd[i] = md[i];
    for (int i = 1; i < N; i++) {
        long long key = sd[i];
        int j = i - 1;
        while (j >= 0 && sd[j] > key) {
            sd[j + 1] = sd[j];
            j--;
        }
        sd[j + 1] = key;
    }
}

// Binary search: how many sorted values are <= X; comps gets the number of comparisons.
int binaryCount(long long sd[], int N, long long X, int &comps) {
    int lo = 0, hi = N;
    comps = 0;
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        comps++;
        if (sd[mid] <= X) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

// Linear search: how many sorted values are <= X; comps gets the number of comparisons.
int linearCount(long long sd[], int N, long long X, int &comps) {
    int pos = 0;
    comps = 0;
    while (pos < N) {
        comps++;
        if (sd[pos] > X) break;
        pos++;
    }
    return pos;
}

// For X1=V/N, X2=50000, X3=250000 fills sx[k] = {X, answer, binary comps, linear comps}.
void searchStats(int N, long long md[], long long V, long long sx[][4]) {
    long long sd[MAXM];
    int cb, cl;
    sortDemands(N, md, sd);
    sx[0][0] = V / N;
    sx[1][0] = 50000;
    sx[2][0] = 250000;
    for (int k = 0; k < 3; k++) {
        int ansB = binaryCount(sd, N, sx[k][0], cb);
        int ansL = linearCount(sd, N, sx[k][0], cl);
        sx[k][1] = ansB;
        sx[k][2] = cb;
        sx[k][3] = cl;
        if (ansB != ansL) sx[k][1] = -1;
    }
}

// Prints the four measures of one policy on one line.
void printMeasures(char name, long long r[]) {
    cout << "Policy " << name << ": FULL " << r[0] << ", ZERO " << r[1]
         << ", MIN% " << r[2] << ", AVG% " << r[3] << endl;
}

// Prints the whole Part 2 report (order, table, measures, search results).
void printPart2(int N, long long V, int ord[], long long md[], long long aA[], long long aB[],
                long long aC[], long long mA[], long long mB[], long long mC[], long long sx[][4]) {
    cout << "V = " << V << " litres per day" << endl;
    cout << "Policy A serving order:";
    for (int k = 0; k < N; k++) cout << " " << ord[k] + 1;
    cout << endl << "No      Demand    PolicyA    PolicyB    PolicyC" << endl;
    for (int i = 0; i < N; i++)
        cout << setw(2) << i + 1 << setw(12) << md[i] << setw(11) << aA[i] << setw(11) << aB[i]
             << setw(11) << aC[i] << endl;
    printMeasures('A', mA);
    printMeasures('B', mB);
    printMeasures('C', mC);
    for (int k = 0; k < 3; k++)
        cout << "X = " << sx[k][0] << ": answer " << sx[k][1] << ", binary " << sx[k][2]
             << " comparisons, linear " << sx[k][3] << " comparisons" << endl;
}

// Builds the P2 signature (Policy C is not included).
long long sigPart2(int N, long long V, long long aA[], long long aB[], long long mA[],
                   long long mB[], long long sx[][4]) {
    long long S = 0;
    addSig(S, V);
    for (int i = 0; i < N; i++) addSig(S, aA[i]);
    for (int i = 0; i < N; i++) addSig(S, aB[i]);
    for (int k = 0; k < 4; k++) addSig(S, mA[k]);
    for (int k = 0; k < 4; k++) addSig(S, mB[k]);
    for (int k = 0; k < 3; k++)
        for (int q = 0; q < 4; q++) addSig(S, sx[k][q]);
    return S;
}

// Part 2: shares the water in three ways, prints (if show) and returns P2 signature.
void part2(int id, long long &sig, int show) {
    int par[13], mt[MAXM], ms[MAXM], mlr[MAXM], mlc[MAXM], ord[MAXM], all[MAXM];
    char mc[MAXM][7];
    long long md[MAXM], aA[MAXM], aB[MAXM], aC[MAXM], mA[4], mB[4], mC[4], sx[3][4];
    computeParams(id, par);
    int N = par[iN];
    genMohallas(id, N, mt, ms, mc, mlr, mlc, md);
    long long V = totalDemand(N, md) * par[iPCT] / 100;
    sortOrder(N, ord, mt, md, par[iVAR]);
    policyA(N, ord, md, V, aA);
    for (int i = 0; i < N; i++) all[i] = 1;
    shareProp(N, md, all, V, aB);
    policyC(N, mt, md, V, aC);
    measures(N, md, aA, mA);
    measures(N, md, aB, mB);
    measures(N, md, aC, mC);
    searchStats(N, md, V, sx);
    sig = sigPart2(N, V, aA, aB, mA, mB, sx);
    if (!show) return;
    cout << "===== PART 2: SHARING THE WATER FAIRLY =====" << endl;
    printPart2(N, V, ord, md, aA, aB, aC, mA, mB, mC, sx);
    cout << "P2 SIGNATURE = " << sig << endl;
}

// ---------------------------------------------------------------
// Part 3 : the emergency tanker
// ---------------------------------------------------------------

// Makes the M requests (litres first, then priority); arrays start at index 1.
void genRequests(int id, int M, long long s[], int p[]) {
    long long st;
    startPart(st, id, 3);
    for (int j = 1; j <= M; j++) {
        s[j] = rnd(st, 10, 90) * 100;
        p[j] = rnd(st, 1, 9);
    }
}

// Recursive search over requests j..M: first TAKE, then SKIP. ver = 1, 2 or 3 (see the
// assignment). st[0]=best priority, st[1]=best litres, st[2]=number of calls.
void searchTanker(int j, long long L, int P, int ver, int M, long long Q, long long s[], int p[],
                  int suf[], int cur[], int bestG[], long long st[]) {
    st[2]++;
    if (ver == 3 && P + suf[j] < st[0]) return;
    if (j > M) {
        if (L <= Q && (P > st[0] || (P == st[0] && L < st[1]))) {
            st[0] = P;
            st[1] = L;
            for (int k = 0; k < MAXM + 3; k++) bestG[k] = cur[k];
        }
        return;
    }
    if (ver == 1 || L + s[j] <= Q) {
        cur[j] = 1;
        searchTanker(j + 1, L + s[j], P + p[j], ver, M, Q, s, p, suf, cur, bestG, st);
        cur[j] = 0;
    }
    searchTanker(j + 1, L, P, ver, M, Q, s, p, suf, cur, bestG, st);
}

// Runs one version; grp gets the chosen requests (1 = chosen), res = {priority, litres, calls}.
void runVersion(int ver, int M, long long Q, long long s[], int p[], int grp[], long long res[]) {
    int suf[MAXM + 3], cur[MAXM + 3];
    long long st[3];
    suf[M + 1] = 0;
    for (int j = M; j >= 1; j--) suf[j] = suf[j + 1] + p[j];
    for (int j = 0; j < MAXM + 3; j++) {
        cur[j] = 0;
        grp[j] = 0;
    }
    st[0] = 0;
    st[1] = 0;
    st[2] = 0;
    searchTanker(1, 0, 0, ver, M, Q, s, p, suf, cur, grp, st);
    res[0] = st[0];
    res[1] = st[1];
    res[2] = st[2];
}

// Tells if two chosen groups (requests 1..M) are the same.
int sameGroup(int M, int g1[], int g2[]) {
    for (int j = 1; j <= M; j++)
        if (g1[j] != g2[j]) return 0;
    return 1;
}

// Prints the numbers of the chosen requests of group g.
void printGroup(int M, int g[]) {
    for (int j = 1; j <= M; j++)
        if (g[j]) cout << " " << j;
}

// Adds the chosen request numbers of group g (small to large) into signature S.
void sigGroup(int M, int g[], long long &S) {
    for (int j = 1; j <= M; j++)
        if (g[j]) addSig(S, j);
}

// Part 3: tanker planning, prints (if show) and returns P3 signature.
void part3(int id, long long &sig, int show) {
    int par[13], p[MAXM + 3], grp[3][MAXM + 3], sg[MAXM + 3];
    long long s[MAXM + 3], res[3][3], sres[3];
    computeParams(id, par);
    int M = par[iM];
    long long Q = par[iQ];
    genRequests(id, M, s, p);
    for (int v = 0; v < 3; v++) runVersion(v + 1, M, Q, s, p, grp[v], res[v]);
    int same = sameGroup(M, grp[0], grp[1]) && sameGroup(M, grp[1], grp[2]);
    long long sum4 = s[1] + s[2] + s[3] + s[4];
    long long Q4 = sum4 / 2;
    runVersion(2, 4, Q4, s, p, sg, sres);
    sig = 0;
    for (int j = 1; j <= M; j++) { addSig(sig, s[j]); addSig(sig, p[j]); }
    sigGroup(M, grp[0], sig);
    addSig(sig, res[0][0]);
    addSig(sig, res[0][1]);
    for (int v = 0; v < 3; v++) addSig(sig, res[v][2]);
    addSig(sig, Q4);
    sigGroup(4, sg, sig);
    addSig(sig, sres[0]);
    addSig(sig, sres[1]);
    addSig(sig, sres[2]);
    if (!show) return;
    cout << "===== PART 3: THE EMERGENCY TANKER =====" << endl;
    cout << "Tanker capacity Q = " << Q << " litres, requests M = " << M << endl;
    for (int j = 1; j <= M; j++)
        cout << "Request " << setw(2) << j << ": " << setw(5) << s[j] << " litres, priority " << p[j] << endl;
    cout << "Best group:";
    printGroup(M, grp[0]);
    cout << " (" << res[0][1] << " litres, priority " << res[0][0] << ")" << endl;
    for (int v = 0; v < 3; v++) cout << "Calls of Version " << v + 1 << " = " << res[v][2] << endl;
    cout << "SAME ANSWER IN ALL VERSIONS: " << (same ? "YES" : "NO") << endl;
    cout << "Small test: Q4 = " << Q4 << ", best group:";
    printGroup(4, sg);
    cout << " (" << sres[1] << " litres, priority " << sres[0] << "), " << sres[2] << " calls" << endl;
    cout << "P3 SIGNATURE = " << sig << endl;
}

// ---------------------------------------------------------------
// Part 4 : map the valley
// ---------------------------------------------------------------

// Fills the map with raw random heights 0..499, row by row.
void buildHeights(long long &st, int R, int C, int h[][MAXC]) {
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) h[i][j] = rnd(st, 0, 499);
}

// One smoothing round: every cell becomes the average of itself and its inside neighbours.
void smoothOnce(int R, int C, int h[][MAXC]) {
    int t[MAXR][MAXC];
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            int sum = h[i][j], cnt = 1;
            if (i > 0) { sum += h[i - 1][j]; cnt++; }
            if (i < R - 1) { sum += h[i + 1][j]; cnt++; }
            if (j > 0) { sum += h[i][j - 1]; cnt++; }
            if (j < C - 1) { sum += h[i][j + 1]; cnt++; }
            t[i][j] = sum / cnt;
        }
    }
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) h[i][j] = t[i][j];
}

// Adds the valley shape: 12 * (distance from a random centre) to every cell.
void addValley(long long &st, int R, int C, int h[][MAXC]) {
    int cr = rnd(st, 0, R - 1);
    int cc = rnd(st, 0, C - 1);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) h[i][j] += 12 * (myAbs(i - cr) + myAbs(j - cc));
}

// Puts cnt marks (1 = well, 2 = rock) on random free cells of kind[][].
void placeMarks(long long &st, int R, int C, int kind[][MAXC], int cnt, int mark) {
    for (int k = 0; k < cnt; k++) {
        int r = rnd(st, 0, R - 1);
        int c = rnd(st, 0, C - 1);
        while (kind[r][c] != 0) {
            r = rnd(st, 0, R - 1);
            c = rnd(st, 0, C - 1);
        }
        kind[r][c] = mark;
    }
}

// Makes the storm: rain in mm for every cell (0 on rocks and where it would be negative).
void makeRain(long long &st, int R, int C, int kind[][MAXC], int rain[][MAXC]) {
    int sr = rnd(st, 0, R - 1);
    int sc = rnd(st, 0, C - 1);
    int P = rnd(st, 60, 120);
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            int v = P - 6 * (myAbs(i - sr) + myAbs(j - sc));
            if (v < 0 || kind[i][j] == 2) v = 0;
            rain[i][j] = v;
        }
    }
}

// Builds the complete map of this ID: heights, wells/rocks (kind) and rain.
void buildMap(int id, int par[], int h[][MAXC], int kind[][MAXC], int rain[][MAXC]) {
    long long st;
    int R = par[iR], C = par[iC];
    startPart(st, id, 4);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) kind[i][j] = 0;
    buildHeights(st, R, C, h);
    for (int k = 0; k < par[iSM]; k++) smoothOnce(R, C, h);
    addValley(st, R, C, h);
    placeMarks(st, R, C, kind, par[iKW], 1);
    placeMarks(st, R, C, kind, par[iKB], 2);
    makeRain(st, R, C, kind, rain);
}

// Gives the step (dr, dc) of the direction letter N, E, S or W.
void dirDelta(char ch, int &dr, int &dc) {
    dr = 0;
    dc = 0;
    if (ch == 'N') dr = -1;
    else if (ch == 'S') dr = 1;
    else if (ch == 'E') dc = 1;
    else dc = -1;
}

// Finds where the water of cell (r,c) goes next: (nr,nc); the cell itself if it is a sink.
void nextCell(int r, int c, int h[][MAXC], int kind[][MAXC], int R, int C, int dir, int &nr, int &nc) {
    nr = r;
    nc = c;
    if (kind[r][c] != 0) return;
    int best = h[r][c];
    for (int k = 0; k < 4; k++) {
        int dr, dc;
        dirDelta(DIRS[dir][k], dr, dc);
        int rr = r + dr, cc = c + dc;
        if (rr < 0 || rr >= R || cc < 0 || cc >= C || kind[rr][cc] == 2) continue;
        if (h[rr][cc] < best) {
            best = h[rr][cc];
            nr = rr;
            nc = cc;
        }
    }
}

// Recursive findSink WITH memory: answer (sr,sc) is saved in mr/mc; every call is counted.
void sinkMem(int r, int c, int nr[][MAXC], int nc[][MAXC], int mr[][MAXC], int mc[][MAXC],
             int &sr, int &sc, int &calls) {
    calls++;
    if (mr[r][c] != -1) {
        sr = mr[r][c];
        sc = mc[r][c];
        return;
    }
    if (nr[r][c] == r && nc[r][c] == c) {
        sr = r;
        sc = c;
    } else {
        sinkMem(nr[r][c], nc[r][c], nr, nc, mr, mc, sr, sc, calls);
    }
    mr[r][c] = sr;
    mc[r][c] = sc;
}

// Recursive findSink WITHOUT memory: follows the water to the sink; every call is counted.
void sinkNo(int r, int c, int nr[][MAXC], int nc[][MAXC], int &sr, int &sc, int &calls) {
    calls++;
    if (nr[r][c] == r && nc[r][c] == c) {
        sr = r;
        sc = c;
        return;
    }
    sinkNo(nr[r][c], nc[r][c], nr, nc, sr, sc, calls);
}

// Tells if sink (ar,ac) comes before sink (br,bc): lower height, then row, then column.
int sinkBefore(int ar, int ac, int br, int bc, int h[][MAXC]) {
    if (h[ar][ac] != h[br][bc]) return h[ar][ac] < h[br][bc];
    if (ar != br) return ar < br;
    return ac < bc;
}

// Insertion sort of the sink list (sr, sc) in naming order.
void sortSinks(int ns, int sr[], int sc[], int h[][MAXC]) {
    for (int i = 1; i < ns; i++) {
        int kr = sr[i], kc = sc[i];
        int j = i - 1;
        while (j >= 0 && sinkBefore(kr, kc, sr[j], sc[j], h)) {
            sr[j + 1] = sr[j];
            sc[j + 1] = sc[j];
            j--;
        }
        sr[j + 1] = kr;
        sc[j + 1] = kc;
    }
}

// Name of basin number k: A..Z then a..z.
char basinLetter(int k) {
    if (k < 26) return (char)('A' + k);
    if (k < 52) return (char)('a' + k - 26);
    return '?';
}

// Finds all sinks and basins. bidx = basin number of each cell (-1 for rock);
// bi[k] = {sink row, sink col, sink height, cells}; bw[k] = water; nb = number of basins;
// calls[0] = calls with memory, calls[1] = calls without memory.
void analyzeMap(int R, int C, int h[][MAXC], int kind[][MAXC], int rain[][MAXC], int dir,
                int bidx[][MAXC], int bi[][4], long long bw[], int &nb, int calls[]) {
    int nr[MAXR][MAXC], nc[MAXR][MAXC], mr[MAXR][MAXC], mc[MAXR][MAXC], sid[MAXR][MAXC];
    int sr[MAXS], sc[MAXS], ns = 0, a, b;
    calls[0] = 0;
    calls[1] = 0;
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            nextCell(i, j, h, kind, R, C, dir, nr[i][j], nc[i][j]);
            mr[i][j] = -1;
            mc[i][j] = -1;
            sid[i][j] = -1;
        }
    }
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            if (kind[i][j] == 2) continue;
            sinkMem(i, j, nr, nc, mr, mc, a, b, calls[0]);
            sinkNo(i, j, nr, nc, a, b, calls[1]);
            if (nr[i][j] == i && nc[i][j] == j) { sr[ns] = i; sc[ns] = j; ns++; }
        }
    }
    sortSinks(ns, sr, sc, h);
    nb = ns;
    for (int k = 0; k < ns; k++) {
        sid[sr[k]][sc[k]] = k;
        bi[k][0] = sr[k];
        bi[k][1] = sc[k];
        bi[k][2] = h[sr[k]][sc[k]];
        bi[k][3] = 0;
        bw[k] = 0;
    }
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            bidx[i][j] = -1;
            if (kind[i][j] == 2) continue;
            int k = sid[mr[i][j]][mc[i][j]];
            bidx[i][j] = k;
            bi[k][3]++;
            bw[k] += (long long)rain[i][j] * 200;
        }
    }
}

// Prints the height map.
void printHeights(int R, int C, int h[][MAXC]) {
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) cout << setw(5) << h[i][j];
        cout << endl;
    }
}

// Prints the flow map: arrows ^ > v <, o sink, W well, # rock.
void printFlow(int R, int C, int h[][MAXC], int kind[][MAXC], int dir) {
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            int a, b;
            char ch;
            nextCell(i, j, h, kind, R, C, dir, a, b);
            if (kind[i][j] == 2) ch = '#';
            else if (kind[i][j] == 1) ch = 'W';
            else if (a < i) ch = '^';
            else if (a > i) ch = 'v';
            else if (b > j) ch = '>';
            else if (b < j) ch = '<';
            else ch = 'o';
            cout << ch << ' ';
        }
        cout << endl;
    }
}

// Fills bm with the basin letter of every cell ('#' for rocks).
void basinChars(int R, int C, int kind[][MAXC], int bidx[][MAXC], char bm[][MAXC]) {
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) bm[i][j] = (kind[i][j] == 2) ? '#' : basinLetter(bidx[i][j]);
}

// Prints the basin map.
void printBasinMap(int R, int C, char bm[][MAXC]) {
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) cout << bm[i][j] << ' ';
        cout << endl;
    }
}

// Prints the basin table.
void printBasinTable(int nb, int bi[][4], long long bw[], int kind[][MAXC]) {
    cout << "Basin  Sink(r,c)  Height  Type     Cells  Water(litres)" << endl;
    for (int k = 0; k < nb; k++) {
        cout << setw(3) << basinLetter(k) << "    (" << setw(2) << bi[k][0] << "," << setw(2) << bi[k][1]
             << ")   " << setw(6) << bi[k][2] << "  "
             << (kind[bi[k][0]][bi[k][1]] == 1 ? "WELL   " : "NATURAL") << setw(6) << bi[k][3]
             << setw(10) << bw[k] << endl;
    }
}

// Builds the P4 signature.
long long sigPart4(int R, int C, int h[][MAXC], char bm[][MAXC], int nb, int bi[][4],
                   long long bw[], int calls[]) {
    long long S = 0;
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) addSig(S, h[i][j]);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) addSig(S, (int)bm[i][j]);
    for (int k = 0; k < nb; k++) {
        addSig(S, bi[k][0]);
        addSig(S, bi[k][1]);
        addSig(S, bi[k][3]);
        addSig(S, bw[k]);
    }
    addSig(S, calls[0]);
    addSig(S, calls[1]);
    return S;
}

// Part 4: builds and studies the map, prints (if show) and returns P4 signature.
void part4(int id, long long &sig, int show) {
    int par[13], h[MAXR][MAXC], kind[MAXR][MAXC], rain[MAXR][MAXC], bidx[MAXR][MAXC];
    int bi[MAXS][4], nb, calls[2];
    char bm[MAXR][MAXC];
    long long bw[MAXS];
    computeParams(id, par);
    int R = par[iR], C = par[iC];
    buildMap(id, par, h, kind, rain);
    analyzeMap(R, C, h, kind, rain, par[iDIR], bidx, bi, bw, nb, calls);
    basinChars(R, C, kind, bidx, bm);
    sig = sigPart4(R, C, h, bm, nb, bi, bw, calls);
    if (!show) return;
    cout << "===== PART 4: MAP THE VALLEY =====" << endl;
    cout << "Map " << R << " x " << C << ", direction order " << DIRS[par[iDIR]] << endl;
    cout << "Height map:" << endl;
    printHeights(R, C, h);
    cout << "Flow map:" << endl;
    printFlow(R, C, h, kind, par[iDIR]);
    cout << "Basin map:" << endl;
    printBasinMap(R, C, bm);
    printBasinTable(nb, bi, bw, kind);
    cout << "Calls with memory: " << calls[0] << ", without memory: " << calls[1] << endl;
    cout << "P4 SIGNATURE = " << sig << endl;
}

// Reads r lines of c heights each from the input into h; returns 0 if fine, 1 if a value is bad,
// 2 if a value is missing.
int readMapLines(int r, int c, int h[][MAXC]) {
    char line[101], w[MAXW][WLEN];
    int err = 0;
    for (int i = 0; i < r; i++) {
        line[0] = '\0';
        cin.getline(line, 101);
        int nw = splitWords(line, w, MAXW);
        for (int j = 0; j < c; j++) {
            h[i][j] = 0;
            if (j >= nw) { if (err == 0) err = 2; }
            else if (myToNum(w[j], h[i][j]) != 0) err = 1;
        }
    }
    return err;
}

// Command TESTMAP r c: reads a small map (no wells, rocks or rain) and prints flow, basins, table.
void testMap(int id, int r, int c) {
    int par[13], h[MAXR][MAXC], kind[MAXR][MAXC], rain[MAXR][MAXC], bidx[MAXR][MAXC];
    int bi[MAXS][4], nb, calls[2];
    char bm[MAXR][MAXC];
    long long bw[MAXS];
    computeParams(id, par);
    int err = readMapLines(r, c, h);
    if (err == 1) { cout << "ERROR: bad number" << endl; return; }
    if (err == 2) { cout << "ERROR: missing value" << endl; return; }
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++) { kind[i][j] = 0; rain[i][j] = 0; }
    analyzeMap(r, c, h, kind, rain, par[iDIR], bidx, bi, bw, nb, calls);
    basinChars(r, c, kind, bidx, bm);
    cout << "Flow map (direction order " << DIRS[par[iDIR]] << "):" << endl;
    printFlow(r, c, h, kind, par[iDIR]);
    cout << "Basin map:" << endl;
    printBasinMap(r, c, bm);
    printBasinTable(nb, bi, bw, kind);
    cout << "Calls with memory: " << calls[0] << ", without memory: " << calls[1] << endl;
}

// ---------------------------------------------------------------
// Part 5 : connect the reservoirs
// ---------------------------------------------------------------

// Makes the pipe matrix A (n x n) of this ID: random pipes, then pipes that join everybody.
void genPipes(int id, int n, long long A[][MAXP]) {
    long long st;
    startPart(st, id, 5);
    for (int i = 0; i < MAXP; i++)
        for (int j = 0; j < MAXP; j++) A[i][j] = 0;
    for (int u = 0; u < n; u++) {
        for (int v = u + 1; v < n; v++) {
            if (rnd(st, 1, 100) <= 40) {
                A[u][v] = 1;
                A[v][u] = 1;
            }
        }
    }
    for (int v = 1; v < n; v++) {
        int has = 0;
        for (int u = 0; u < v; u++)
            if (A[u][v] == 1) has = 1;
        if (!has) {
            A[v - 1][v] = 1;
            A[v][v - 1] = 1;
        }
    }
}

// Lists all pipes (u < v) in order; np gets the number of pipes.
void listPipes(int n, long long A[][MAXP], int pu[], int pv[], int &np) {
    np = 0;
    for (int u = 0; u < n; u++) {
        for (int v = u + 1; v < n; v++) {
            if (A[u][v] == 1) {
                pu[np] = u;
                pv[np] = v;
                np++;
            }
        }
    }
}

// Matrix product Z = X x Y (n x n), every value kept modulo 1000003 (Z may be X or Y).
void matMul(int n, long long X[][MAXP], long long Y[][MAXP], long long Z[][MAXP]) {
    long long t[MAXP][MAXP];
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            long long sum = 0;
            for (int k = 0; k < n; k++) sum = (sum + X[i][k] * Y[k][j] % 1000003) % 1000003;
            t[i][j] = sum;
        }
    }
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) Z[i][j] = t[i][j];
}

// Copies matrix X into Z (n x n).
void matCopy(int n, long long X[][MAXP], long long Z[][MAXP]) {
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) Z[i][j] = X[i][j];
}

// Method 1: W = A^K by repeated multiplication; mults gets the number of multiplications.
void walksRepeated(int n, long long A[][MAXP], int K, long long W[][MAXP], int &mults) {
    mults = 0;
    matCopy(n, A, W);
    for (int k = 1; k < K; k++) {
        matMul(n, W, A, W);
        mults++;
    }
}

// Method 2 (recursive): res = A^k; every matrix multiplication is counted in mults.
void powerRec(int n, long long A[][MAXP], int k, long long res[][MAXP], int &mults) {
    if (k == 1) {
        matCopy(n, A, res);
        return;
    }
    long long H[MAXP][MAXP];
    powerRec(n, A, k / 2, H, mults);
    matMul(n, H, H, res);
    mults++;
    if (k % 2 == 1) {
        matMul(n, res, A, res);
        mults++;
    }
}

// Recursive determinant of an s x s matrix (expands along row 0 for every column);
// calls gets the number of calls of this function.
long long detRec(int s, long long m[][MAXP], long long &calls) {
    calls++;
    if (s == 1) return m[0][0];
    long long total = 0;
    for (int col = 0; col < s; col++) {
        long long minor[MAXP][MAXP];
        for (int i = 1; i < s; i++) {
            int cc = 0;
            for (int j = 0; j < s; j++) {
                if (j != col) {
                    minor[i - 1][cc] = m[i][j];
                    cc++;
                }
            }
        }
        long long term = m[0][col] * detRec(s - 1, minor, calls);
        if (col % 2 == 0) total += term;
        else total -= term;
    }
    return total;
}

// Builds the Laplacian matrix L (n x n) of the pipe network.
void buildLaplacian(int n, long long A[][MAXP], long long L[][MAXP]) {
    for (int i = 0; i < n; i++) {
        long long deg = 0;
        for (int j = 0; j < n; j++) {
            if (i != j && A[i][j] == 1) {
                deg++;
                L[i][j] = -1;
            } else {
                L[i][j] = 0;
            }
        }
        L[i][i] = deg;
    }
}

// Recursive visit: marks every reservoir that can be reached from u using the pipes in g.
void visitRec(int u, int n, int g[][MAXP], int seen[]) {
    seen[u] = 1;
    for (int v = 0; v < n; v++)
        if (g[u][v] == 1 && !seen[v]) visitRec(v, n, g, seen);
}

// Checks one group of pipes (indexes in sel): counts it as a plan if everything is reached.
void checkGroup(int n, int need, int sel[], int pu[], int pv[], long long &plans) {
    int g[MAXP][MAXP], seen[MAXP];
    for (int i = 0; i < n; i++) {
        seen[i] = 0;
        for (int j = 0; j < n; j++) g[i][j] = 0;
    }
    for (int k = 0; k < need; k++) {
        g[pu[sel[k]]][pv[sel[k]]] = 1;
        g[pv[sel[k]]][pu[sel[k]]] = 1;
    }
    visitRec(0, n, g, seen);
    int all = 1;
    for (int i = 0; i < n; i++)
        if (!seen[i]) all = 0;
    if (all) plans++;
}

// Recursive: builds every group of 'need' pipes (increasing pipe numbers) and checks it.
void chooseRec(int idx, int taken, int need, int np, int sel[], int pu[], int pv[], int n,
               long long &groups, long long &plans) {
    if (taken == need) {
        groups++;
        checkGroup(n, need, sel, pu, pv, plans);
        return;
    }
    if (idx == np || np - idx < need - taken) return;
    sel[taken] = idx;
    chooseRec(idx + 1, taken + 1, need, np, sel, pu, pv, n, groups, plans);
    chooseRec(idx + 1, taken, need, np, sel, pu, pv, n, groups, plans);
}

// Counts pipe plans in two ways. res = {plans by determinant, det calls, groups checked, plans by groups}.
void countPlans(int n, long long A[][MAXP], int pu[], int pv[], int np, long long res[]) {
    long long L[MAXP][MAXP];
    int sel[MAXP * MAXP];
    buildLaplacian(n, A, L);
    res[1] = 0;
    res[0] = detRec(n - 1, L, res[1]);
    res[2] = 0;
    res[3] = 0;
    chooseRec(0, 0, n - 1, np, sel, pu, pv, n, res[2], res[3]);
}

// Prints the plan counts of both methods.
void printPlans(long long res[]) {
    cout << "Pipe plans by determinant: " << res[0] << " (det calls " << res[1] << ")" << endl;
    cout << "Pipe plans by trying groups: " << res[3] << " (groups checked " << res[2] << ")" << endl;
}

// Builds the P5 signature.
long long sigPart5(int n, int np, int pu[], int pv[], long long W[][MAXP], int m1, int m2, long long res[]) {
    long long S = 0;
    addSig(S, n);
    addSig(S, np);
    for (int k = 0; k < np; k++) {
        addSig(S, pu[k]);
        addSig(S, pv[k]);
    }
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) addSig(S, W[i][j]);
    addSig(S, m1);
    addSig(S, m2);
    addSig(S, res[0]);
    addSig(S, res[1]);
    addSig(S, res[2]);
    addSig(S, res[3]);
    return S;
}

// Prints the matrix A and the number of pipes at each reservoir.
void printNetwork(int n, long long A[][MAXP], int pu[], int pv[], int np) {
    cout << "Pipes (" << np << "):";
    for (int k = 0; k < np; k++) cout << " " << (char)('A' + pu[k]) << (char)('A' + pv[k]);
    cout << endl << "Matrix A:" << endl;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) cout << A[i][j] << ' ';
        cout << endl;
    }
}

// Prints the diagonal of A^2 and the walk matrix W.
void printWalks(int n, long long A[][MAXP], long long W[][MAXP]) {
    long long S2[MAXP][MAXP];
    matMul(n, A, A, S2);
    cout << "Diagonal of A^2 (= pipes at each reservoir):";
    for (int i = 0; i < n; i++) cout << " " << S2[i][i];
    cout << endl << "Matrix W = A^K (mod 1000003):" << endl;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) cout << setw(8) << W[i][j];
        cout << endl;
    }
}

// Part 5: pipe network, walks and pipe plans; prints (if show) and returns P5 signature.
void part5(int id, long long &sig, int show) {
    int par[13], pu[MAXP * MAXP], pv[MAXP * MAXP], np, m1, m2;
    long long A[MAXP][MAXP], W[MAXP][MAXP], W2[MAXP][MAXP], res[4];
    computeParams(id, par);
    int n = par[iNR];
    genPipes(id, n, A);
    listPipes(n, A, pu, pv, np);
    walksRepeated(n, A, par[iK], W, m1);
    m2 = 0;
    powerRec(n, A, par[iK], W2, m2);
    countPlans(n, A, pu, pv, np, res);
    sig = sigPart5(n, np, pu, pv, W, m1, m2, res);
    if (!show) return;
    int same = 1;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (W[i][j] != W2[i][j]) same = 0;
    cout << "===== PART 5: CONNECT THE RESERVOIRS =====" << endl;
    printNetwork(n, A, pu, pv, np);
    printWalks(n, A, W);
    cout << "Walk length K = " << par[iK] << ", multiplications: Method 1 = " << m1
         << ", Method 2 = " << m2 << ", same matrix: " << (same ? "YES" : "NO") << endl;
    printPlans(res);
    cout << "P5 SIGNATURE = " << sig << endl;
}

// Command TESTPIPES n m: reads m pipes like "A B" and prints the plans by both methods.
void testPipes(int n, int m) {
    char line[101], w[MAXW][WLEN];
    long long A[MAXP][MAXP], res[4];
    int pu[MAXP * MAXP], pv[MAXP * MAXP], np;
    for (int i = 0; i < MAXP; i++)
        for (int j = 0; j < MAXP; j++) A[i][j] = 0;
    for (int k = 0; k < m; k++) {
        line[0] = '\0';
        cin.getline(line, 101);
        myUpper(line);
        int nw = splitWords(line, w, MAXW);
        if (nw < 2) { cout << "ERROR: missing value" << endl; continue; }
        int u = w[0][0] - 'A', v = w[1][0] - 'A';
        if (myLen(w[0]) != 1 || myLen(w[1]) != 1 || u < 0 || v < 0 || u >= n || v >= n || u == v) {
            cout << "ERROR: bad number" << endl;
            continue;
        }
        A[u][v] = 1;
        A[v][u] = 1;
    }
    listPipes(n, A, pu, pv, np);
    printNetwork(n, A, pu, pv, np);
    countPlans(n, A, pu, pv, np, res);
    printPlans(res);
}

// ---------------------------------------------------------------
// Part 6 : the control room
// ---------------------------------------------------------------

// Writes the number v in digits into out at position pos (pos moves on).
void writeNum(int v, char out[], int &pos) {
    if (v >= 10) writeNum(v / 10, out, pos);
    out[pos] = (char)('0' + v % 10);
    pos++;
}

// Run-length encodes one row of C characters into out (count written only if more than 1).
void encodeRow(const char row[], int C, char out[], int &pos) {
    int i = 0;
    while (i < C) {
        int j = i;
        while (j < C && row[j] == row[i]) j++;
        if (j - i > 1) writeNum(j - i, out, pos);
        out[pos] = row[i];
        pos++;
        i = j;
    }
}

// Builds the SMS report: KAREZ + 6-digit ID + ':' + encoded rows joined by '/'.
void buildReport(int id, int R, int C, char bm[][MAXC], char rep[]) {
    int pos = 0;
    const char head[] = "KAREZ";
    for (int k = 0; head[k] != '\0'; k++) { rep[pos] = head[k]; pos++; }
    int div = 100000;
    for (int k = 0; k < 6; k++) {
        rep[pos] = (char)('0' + (id / div) % 10);
        pos++;
        div /= 10;
    }
    rep[pos] = ':';
    pos++;
    for (int i = 0; i < R; i++) {
        if (i > 0) { rep[pos] = '/'; pos++; }
        encodeRow(bm[i], C, rep, pos);
    }
    rep[pos] = '\0';
}

// Hash of the report: h = (h*131 + ch) % 1000000007.
long long reportHash(const char rep[]) {
    long long hv = 0;
    for (int i = 0; rep[i] != '\0'; i++) hv = (hv * 131 + rep[i]) % MOD;
    return hv;
}

// Decodes the report back into a map and compares it with bm; returns 1 if equal, else 0.
int roundTrip(const char rep[], int R, int C, char bm[][MAXC]) {
    int pos = 0, ok = 1;
    while (rep[pos] != '\0' && rep[pos] != ':') pos++;
    if (rep[pos] == ':') pos++;
    for (int i = 0; i < R; i++) {
        int col = 0;
        while (rep[pos] != '\0' && rep[pos] != '/') {
            int cnt = 0;
            if (rep[pos] >= '0' && rep[pos] <= '9') {
                while (rep[pos] >= '0' && rep[pos] <= '9') { cnt = cnt * 10 + (rep[pos] - '0'); pos++; }
            } else {
                cnt = 1;
            }
            char ch = rep[pos];
            pos++;
            for (int k = 0; k < cnt; k++) {
                if (col >= C || bm[i][col] != ch) ok = 0;
                col++;
            }
        }
        if (col != C) ok = 0;
        if (rep[pos] == '/') pos++;
    }
    if (rep[pos] != '\0') ok = 0;
    return ok;
}

// Basin supply: inB[i] = basin of mohalla i (-1 if cut off), rec[i] = litres received.
// res = {litres delivered, mohallas cut off, water left in all basins}.
void supplyBasins(int N, int mlr[], int mlc[], long long md[], int R, int C, int kind[][MAXC],
                  int bidx[][MAXC], int nb, long long bw[], int inB[], long long rec[], long long res[]) {
    long long tmp[MAXM];
    int inc[MAXM];
    res[0] = 0;
    res[1] = 0;
    res[2] = 0;
    for (int i = 0; i < N; i++) {
        int r = mlr[i] * R / 100, c = mlc[i] * C / 100;
        rec[i] = 0;
        if (kind[r][c] == 2) { inB[i] = -1; res[1]++; }
        else inB[i] = bidx[r][c];
    }
    for (int k = 0; k < nb; k++) {
        long long dsum = 0, used = 0;
        for (int i = 0; i < N; i++) {
            inc[i] = (inB[i] == k);
            if (inc[i]) dsum += md[i];
        }
        if (dsum <= bw[k]) {
            for (int i = 0; i < N; i++)
                if (inc[i]) rec[i] = md[i];
        } else {
            shareProp(N, md, inc, bw[k], tmp);
            for (int i = 0; i < N; i++)
                if (inc[i]) rec[i] = tmp[i];
        }
        for (int i = 0; i < N; i++)
            if (inc[i]) used += rec[i];
        res[0] += used;
        res[2] += bw[k] - used;
    }
}

// Prints the supply table and the totals.
void printSupply(int N, char mc[][7], int inB[], long long md[], long long rec[], long long res[]) {
    cout << "No  Code    Basin    Demand  Received  Percent" << endl;
    for (int i = 0; i < N; i++) {
        char b = (inB[i] < 0) ? '#' : basinLetter(inB[i]);
        cout << setw(2) << i + 1 << "  " << mc[i] << "  " << setw(3) << b << setw(10) << md[i]
             << setw(10) << rec[i] << setw(7) << rec[i] * 100 / md[i] << "%" << endl;
    }
    cout << "Litres delivered: " << res[0] << endl;
    cout << "Mohallas cut off: " << res[1] << endl;
    cout << "Water left in all basins: " << res[2] << endl;
}

// Part 6: SMS report and basin supply; prints (if show) and returns P6 signature.
void part6(int id, long long &sig, int show) {
    int par[13], mt[MAXM], ms[MAXM], mlr[MAXM], mlc[MAXM], inB[MAXM];
    int h[MAXR][MAXC], kind[MAXR][MAXC], rain[MAXR][MAXC], bidx[MAXR][MAXC];
    int bi[MAXS][4], nb, calls[2];
    char mc[MAXM][7], bm[MAXR][MAXC], rep[700];
    long long md[MAXM], rec[MAXM], bw[MAXS], res[3];
    computeParams(id, par);
    int N = par[iN], R = par[iR], C = par[iC];
    genMohallas(id, N, mt, ms, mc, mlr, mlc, md);
    buildMap(id, par, h, kind, rain);
    analyzeMap(R, C, h, kind, rain, par[iDIR], bidx, bi, bw, nb, calls);
    basinChars(R, C, kind, bidx, bm);
    buildReport(id, R, C, bm, rep);
    supplyBasins(N, mlr, mlc, md, R, C, kind, bidx, nb, bw, inB, rec, res);
    int len = myLen(rep), sms = (len + 159) / 160;
    long long hv = reportHash(rep);
    sig = 0;
    addSig(sig, len);
    addSig(sig, sms);
    addSig(sig, hv);
    for (int i = 0; i < N; i++) {
        addSig(sig, (inB[i] < 0) ? (int)'#' : (int)basinLetter(inB[i]));
        addSig(sig, rec[i]);
    }
    addSig(sig, res[0]);
    addSig(sig, res[2]);
    if (!show) return;
    cout << "===== PART 6: THE CONTROL ROOM =====" << endl;
    cout << "Report: " << rep << endl;
    cout << "Length " << len << ", SMS needed " << sms << ", hash " << hv << endl;
    cout << "ROUND TRIP: " << (roundTrip(rep, R, C, bm) ? "OK" : "FAILED") << endl;
    printSupply(N, mc, inB, md, rec, res);
    cout << "P6 SIGNATURE = " << sig << endl;
}

// ---------------------------------------------------------------
// FIND, ALL, SIGN
// ---------------------------------------------------------------

// Sorts mohalla numbers by code (insertion sort with own text compare).
void sortByCode(int N, char mc[][7], int idx[]) {
    for (int i = 0; i < N; i++) idx[i] = i;
    for (int i = 1; i < N; i++) {
        int key = idx[i];
        int j = i - 1;
        while (j >= 0 && myCmp(mc[key], mc[idx[j]]) < 0) {
            idx[j + 1] = idx[j];
            j--;
        }
        idx[j + 1] = key;
    }
}

// Binary search for a code in the sorted code list; returns the mohalla number (0-based) or -1.
// comps gets the number of comparisons.
int findCode(int N, char mc[][7], int idx[], const char code[], int &comps) {
    int lo = 0, hi = N - 1;
    comps = 0;
    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        int c = myCmp(code, mc[idx[mid]]);
        comps++;
        if (c == 0) return idx[mid];
        if (c < 0) hi = mid - 1;
        else lo = mid + 1;
    }
    return -1;
}

// Command FIND: finds a mohalla by code and prints it.
void cmdFind(int id, char code[]) {
    int par[13], mt[MAXM], ms[MAXM], mlr[MAXM], mlc[MAXM], idx[MAXM], comps;
    char mc[MAXM][7];
    long long md[MAXM];
    computeParams(id, par);
    int N = par[iN];
    genMohallas(id, N, mt, ms, mc, mlr, mlc, md);
    sortByCode(N, mc, idx);
    int f = findCode(N, mc, idx, code, comps);
    if (f < 0) {
        cout << "NOT FOUND: " << code << " (" << comps << " comparisons)" << endl;
        return;
    }
    cout << "FOUND: mohalla " << f + 1 << " (" << mc[f] << "), type " << TL[mt[f]] << ", size "
         << ms[f] << ", demand " << md[f] << ", location (" << mlr[f] << ", " << mlc[f] << "), "
         << comps << " comparisons" << endl;
}

// Runs Parts 0..6; prints each part if show; then prints all signatures and FINAL.
void runAll(int id, int show) {
    long long sg[7], fin = 0;
    part0(id, sg[0], show);
    part1(id, sg[1], show);
    part2(id, sg[2], show);
    part3(id, sg[3], show);
    part4(id, sg[4], show);
    part5(id, sg[5], show);
    part6(id, sg[6], show);
    for (int k = 0; k < 7; k++) addSig(fin, sg[k]);
    if (show) cout << "===== ALL SIGNATURES =====" << endl;
    for (int k = 0; k < 7; k++) cout << "P" << k << " SIGNATURE = " << sg[k] << endl;
    cout << "FINAL = " << fin << endl;
}

// ---------------------------------------------------------------
// Command system
// ---------------------------------------------------------------

// Prints the list of commands.
void printHelp() {
    cout << "Commands: ID n | PARAMS | PEOPLE | SHARE | TANKER | MAP | PIPES | REPORT" << endl;
    cout << "          FIND code | TESTMAP r c | TESTPIPES n m | ALL | SIGN | HELP | QUIT" << endl;
}

// Gives the command number of a capital-letter word, or -1 if it is not a command.
int cmdNumber(const char word[]) {
    for (int i = 0; i < 15; i++)
        if (myCmp(word, CMDS[i]) == 0) return i;
    return -1;
}

// Reads word number idx as a number into val; prints the error and returns 0 if it is missing or bad.
int getArg(char w[][WLEN], int nw, int idx, int &val) {
    if (idx >= nw) {
        cout << "ERROR: missing value" << endl;
        return 0;
    }
    if (myToNum(w[idx], val) != 0) {
        cout << "ERROR: bad number" << endl;
        return 0;
    }
    return 1;
}

// Command ID n: sets the ID and prints Part 0.
void cmdSetId(char w[][WLEN], int nw, int &id, int &idSet) {
    int v;
    long long sg;
    if (!getArg(w, nw, 1, v)) return;
    if (v > 999999) {
        cout << "ERROR: ID must be from 0 to 999999" << endl;
        return;
    }
    id = v;
    idSet = 1;
    part0(id, sg, 1);
}

// Command TESTMAP r c: checks the sizes, then reads and studies the small map.
void cmdTestMap(int id, char w[][WLEN], int nw) {
    int r, c;
    if (!getArg(w, nw, 1, r) || !getArg(w, nw, 2, c)) return;
    if (r < 1 || r > MAXR || c < 1 || c > MAXC) {
        cout << "ERROR: bad number" << endl;
        return;
    }
    testMap(id, r, c);
}

// Command TESTPIPES n m: checks the sizes, then reads and studies the small network.
void cmdTestPipes(char w[][WLEN], int nw) {
    int n, m;
    if (!getArg(w, nw, 1, n) || !getArg(w, nw, 2, m)) return;
    if (n < 2 || n > 8 || m > 60) {
        cout << "ERROR: bad number" << endl;
        return;
    }
    testPipes(n, m);
}

// Chooses the action with a switch on the command number; returns 1 for QUIT.
int runCommand(int cmd, char w[][WLEN], int nw, int &id, int &idSet) {
    long long sg;
    if (cmd < 0) {
        cout << "ERROR: unknown command" << endl;
        return 0;
    }
    if (cmd != 0 && cmd != 13 && cmd != 14 && !idSet) {
        cout << "ERROR: give ID first" << endl;
        return 0;
    }
    switch (cmd) {
        case 0: cmdSetId(w, nw, id, idSet); break;
        case 1: part0(id, sg, 1); break;
        case 2: part1(id, sg, 1); break;
        case 3: part2(id, sg, 1); break;
        case 4: part3(id, sg, 1); break;
        case 5: part4(id, sg, 1); break;
        case 6: part5(id, sg, 1); break;
        case 7: part6(id, sg, 1); break;
        case 8:
            if (nw < 2) cout << "ERROR: missing value" << endl;
            else { myUpper(w[1]); cmdFind(id, w[1]); }
            break;
        case 9: cmdTestMap(id, w, nw); break;
        case 10: cmdTestPipes(w, nw); break;
        case 11: runAll(id, 1); break;
        case 12: runAll(id, 0); break;
        case 13: printHelp(); break;
        default: return 1;
    }
    return 0;
}

int main() {
    char line[101], words[MAXW][WLEN];
    int id = 0, idSet = 0, quit = 0;
    cout << "KAREZ-26 by " << NAME << ", CMS ID " << CMSTXT << endl;
    while (!quit) {
        line[0] = '\0';
        cin.getline(line, 101);
        if (cin.eof() && line[0] == '\0') break;
        if (cin.fail() && !cin.eof()) { cin.clear(); cin.ignore(100000, '\n'); }
        int nw = splitWords(line, words, MAXW);
        if (nw > 0) {
            int len = myLen(line);
            while (len > 0 && isSep(line[len - 1])) { len--; line[len] = '\0'; }
            cout << ">> " << line << endl;
            myUpper(words[0]);
            quit = runCommand(cmdNumber(words[0]), words, nw, id, idSet);
        }
        if (cin.eof()) quit = 1;
    }
    return 0;
}
