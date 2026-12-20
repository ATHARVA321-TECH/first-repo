# first-repo
it is the first game that i have created  also named as Battleships
// ============================================================
//  BATTLESHIP GAME  -  Player vs Computer  (C++)
//  YOU place your own ships, then take turns firing.
//
//  Placing a ship : type start cell + direction, e.g.  B3 H   or   D7 V
//                   H = horizontal (goes right), V = vertical (goes down)
//                   type  R  to place all remaining ships randomly
//  Firing         : type a target like  B5  or  j10
//  Symbols        : ~ water   S your ship   X hit   O miss
// ============================================================
#include <iostream>
#include <string>
#include <vector>
#include <sstream>
#include <cstdlib>
#include <ctime>
#include <cctype>
using namespace std;

const int SIZE = 10;       // board is 10 x 10
const int NUM_SHIPS = 5;

// Ship names and lengths (same order everywhere)
const string SHIP_NAME[NUM_SHIPS] = {"Carrier", "Battleship", "Cruiser", "Submarine", "Destroyer"};
const int SHIP_LEN[NUM_SHIPS]     = {5, 4, 3, 3, 2};

// ------------------------------------------------------------
// Turns text like "B5" or "j10" into row/col numbers.
// Returns false if the text is not a valid cell.
// ------------------------------------------------------------
bool parseCell(const string &text, int &row, int &col) {
    if (text.size() < 2 || text.size() > 3) return false;
    if (!isalpha((unsigned char)text[0])) return false;

    row = toupper((unsigned char)text[0]) - 'A';

    string numPart = text.substr(1);
    for (size_t i = 0; i < numPart.size(); i++) {
        if (!isdigit((unsigned char)numPart[i])) return false;
    }
    col = atoi(numPart.c_str()) - 1;

    if (row < 0 || row >= SIZE || col < 0 || col >= SIZE) return false;
    return true;
}

// Turns row/col into text like "B5"
string cellName(int row, int col) {
    string s = "";
    s += (char)('A' + row);
    s += to_string(col + 1);
    return s;
}

// ------------------------------------------------------------
// Board class: stores one player's grid
// ------------------------------------------------------------
class Board {
private:
    char cells[SIZE][SIZE];     // what is shown: ~ S X O
    int shipAt[SIZE][SIZE];     // which ship is here (-1 = none)
    int hitsTaken[NUM_SHIPS];   // hits on each ship

public:
    Board() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                cells[r][c] = '~';
                shipAt[r][c] = -1;
            }
        }
        for (int i = 0; i < NUM_SHIPS; i++) hitsTaken[i] = 0;
    }

    // Check whether a ship fits at this place
    bool canPlace(int row, int col, int len, bool horizontal) {
        for (int i = 0; i < len; i++) {
            int r = horizontal ? row : row + i;
            int c = horizontal ? col + i : col;
            if (r < 0 || r >= SIZE || c < 0 || c >= SIZE) return false;
            if (shipAt[r][c] != -1) return false;
        }
        return true;
    }

    // Place ship number 'shipIndex' (call canPlace first!)
    void placeShip(int shipIndex, int row, int col, bool horizontal) {
        for (int i = 0; i < SHIP_LEN[shipIndex]; i++) {
            int r = horizontal ? row : row + i;
            int c = horizontal ? col + i : col;
            shipAt[r][c] = shipIndex;
            cells[r][c] = 'S';
        }
    }

    // Place one ship at a random free position
    void placeShipRandomly(int shipIndex) {
        while (true) {
            int row = rand() % SIZE;
            int col = rand() % SIZE;
            bool horizontal = (rand() % 2 == 0);
            if (canPlace(row, col, SHIP_LEN[shipIndex], horizontal)) {
                placeShip(shipIndex, row, col, horizontal);
                return;
            }
        }
    }

    bool alreadyShot(int row, int col) {
        return cells[row][col] == 'X' || cells[row][col] == 'O';
    }

    // Fire at a cell. Returns 0 = miss, 1 = hit, 2 = hit and sunk.
    // sunkShip receives the index of the ship that sank.
    int shoot(int row, int col, int &sunkShip) {
        sunkShip = -1;
        if (shipAt[row][col] == -1) {
            cells[row][col] = 'O';
            return 0;
        }
        int s = shipAt[row][col];
        cells[row][col] = 'X';
        hitsTaken[s]++;
        if (hitsTaken[s] == SHIP_LEN[s]) {
            sunkShip = s;
            return 2;
        }
        return 1;
    }

    bool allSunk() {
        for (int i = 0; i < NUM_SHIPS; i++) {
            if (hitsTaken[i] < SHIP_LEN[i]) return false;
        }
        return true;
    }

    int shipsLeft() {
        int count = 0;
        for (int i = 0; i < NUM_SHIPS; i++) {
            if (hitsTaken[i] < SHIP_LEN[i]) count++;
        }
        return count;
    }

    char getCell(int row, int col) { return cells[row][col]; }
};

// ------------------------------------------------------------
// Draw a single board (used while placing ships)
// ------------------------------------------------------------
void showOneBoard(Board &b) {
    cout << "\n    ";
    for (int c = 1; c <= SIZE; c++) {
        cout << c << (c < 10 ? "  " : " ");
    }
    cout << "\n";
    for (int r = 0; r < SIZE; r++) {
        cout << " " << (char)('A' + r) << "  ";
        for (int c = 0; c < SIZE; c++) cout << b.getCell(r, c) << "  ";
        cout << "\n";
    }
    cout << "\n";
}

// ------------------------------------------------------------
// Draw both boards side by side (used during the battle)
// ------------------------------------------------------------
void showBoards(Board &player, Board &computer) {
    cout << "\n        YOUR FLEET                    ENEMY WATERS\n";
    cout << "    ";
    for (int c = 1; c <= SIZE; c++) cout << c << (c < 10 ? "  " : " ");
    cout << "     ";
    for (int c = 1; c <= SIZE; c++) cout << c << (c < 10 ? "  " : " ");
    cout << "\n";

    for (int r = 0; r < SIZE; r++) {
        char letter = 'A' + r;
        cout << " " << letter << "  ";
        for (int c = 0; c < SIZE; c++) cout << player.getCell(r, c) << "  ";
        cout << "   " << letter << "  ";
        for (int c = 0; c < SIZE; c++) {
            char ch = computer.getCell(r, c);
            if (ch == 'S') ch = '~';      // hide enemy ships
            cout << ch << "  ";
        }
        cout << "\n";
    }
    cout << "\n";
}

// ------------------------------------------------------------
// Let the player place all 5 ships by hand.
// Returns false if the player quits (or input ends).
// ------------------------------------------------------------
bool placePlayerShips(Board &player) {
    cout << "\n--- PLACE YOUR SHIPS ---\n";
    cout << "Type start cell + direction, e.g.  B3 H  (H = right, V = down).\n";
    cout << "Type R to place the remaining ships randomly, or Q to quit.\n";

    int s = 0;
    while (s < NUM_SHIPS) {
        showOneBoard(player);
        cout << "Place your " << SHIP_NAME[s] << " (length " << SHIP_LEN[s] << "): ";

        string line;
        if (!getline(cin, line)) return false;

        // split the line into words
        stringstream ss(line);
        string first, second, extra;
        ss >> first >> second >> extra;

        if (first.empty()) continue;   // blank line, ask again

        if (first == "q" || first == "Q") return false;

        if (first == "r" || first == "R") {
            for (int i = s; i < NUM_SHIPS; i++) player.placeShipRandomly(i);
            return true;
        }

        int row, col;
        if (!parseCell(first, row, col)) {
            cout << "  Invalid cell. Use a letter A-J then a number 1-10, like B3.\n";
            continue;
        }
        if (second.size() != 1 || !extra.empty() ||
            (toupper((unsigned char)second[0]) != 'H' && toupper((unsigned char)second[0]) != 'V')) {
            cout << "  Add a direction: H (horizontal) or V (vertical). Example: " << first << " H\n";
            continue;
        }
        bool horizontal = (toupper((unsigned char)second[0]) == 'H');

        if (!player.canPlace(row, col, SHIP_LEN[s], horizontal)) {
            cout << "  The ship does not fit there (off the board or overlapping). Try again.\n";
            continue;
        }

        player.placeShip(s, row, col, horizontal);
        s++;
    }
    return true;
}

// ------------------------------------------------------------
// Read the player's move like "B5". Keeps asking until valid.
// ------------------------------------------------------------
bool readMove(Board &enemy, int &row, int &col) {
    while (true) {
        cout << "Enter target (e.g. B5), or Q to quit: ";
        string input;
        if (!(cin >> input)) return false;   // input closed

        if (input == "q" || input == "Q") return false;

        if (!parseCell(input, row, col)) {
            cout << "  Invalid target. Use a letter A-J then a number 1-10.\n";
            continue;
        }
        if (enemy.alreadyShot(row, col)) {
            cout << "  You already fired there. Pick a new spot.\n";
            continue;
        }
        return true;
    }
}

// ------------------------------------------------------------
// Computer's brain: shoots randomly, but after a hit it checks
// the neighbouring cells (like a human would).
// ------------------------------------------------------------
class ComputerAI {
private:
    vector<int> targets;   // cells to try next, stored as row*SIZE+col

    void addTarget(Board &enemy, int r, int c) {
        if (r < 0 || r >= SIZE || c < 0 || c >= SIZE) return;
        if (enemy.alreadyShot(r, c)) return;
        int code = r * SIZE + c;
        for (size_t i = 0; i < targets.size(); i++) {
            if (targets[i] == code) return;   // already queued
        }
        targets.push_back(code);
    }

public:
    void chooseShot(Board &enemy, int &row, int &col) {
        // First use queued targets (next to earlier hits)
        while (!targets.empty()) {
            int code = targets.back();
            targets.pop_back();
            row = code / SIZE;
            col = code % SIZE;
            if (!enemy.alreadyShot(row, col)) return;
        }
        // Otherwise pick a random unshot cell, preferring a checkerboard pattern
        vector<int> good, any;
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (!enemy.alreadyShot(r, c)) {
                    any.push_back(r * SIZE + c);
                    if ((r + c) % 2 == 0) good.push_back(r * SIZE + c);
                }
            }
        }
        int code = good.empty() ? any[rand() % any.size()] : good[rand() % good.size()];
        row = code / SIZE;
        col = code % SIZE;
    }

    void reportResult(Board &enemy, int row, int col, int result) {
        if (result == 1) {          // hit but not sunk: try the neighbours
            addTarget(enemy, row - 1, col);
            addTarget(enemy, row + 1, col);
            addTarget(enemy, row, col - 1);
            addTarget(enemy, row, col + 1);
        } else if (result == 2) {   // sunk: stop chasing
            targets.clear();
        }
    }
};

// ------------------------------------------------------------
// Main game
// ------------------------------------------------------------
int main() {
    srand((unsigned)time(0));

    Board player, computer;
    ComputerAI ai;

    cout << "=====================================\n";
    cout << "        WELCOME TO BATTLESHIP\n";
    cout << "=====================================\n";
    cout << "Place your 5 ships, then sink all 5 enemy ships first!\n";

    // You place your ships by hand; the computer hides its own randomly
    if (!placePlayerShips(player)) {
        cout << "\nGame ended. Thanks for playing!\n";
        return 0;
    }
    for (int i = 0; i < NUM_SHIPS; i++) computer.placeShipRandomly(i);

    cout << "\nAll ships placed. The enemy has hidden its fleet. Let the battle begin!\n";

    while (true) {
        showBoards(player, computer);
        cout << "Your ships left: " << player.shipsLeft()
             << "   Enemy ships left: " << computer.shipsLeft() << "\n\n";

        // ----- Player's turn -----
        int row, col;
        if (!readMove(computer, row, col)) {
            cout << "\nGame ended. Thanks for playing!\n";
            return 0;
        }

        int sunk;
        int result = computer.shoot(row, col, sunk);
        if (result == 0) {
            cout << "You fired at " << cellName(row, col) << " ... MISS.\n";
        } else if (result == 1) {
            cout << "You fired at " << cellName(row, col) << " ... HIT!\n";
        } else {
            cout << "You fired at " << cellName(row, col) << " ... HIT! You sunk their "
                 << SHIP_NAME[sunk] << "!\n";
        }

        if (computer.allSunk()) {
            showBoards(player, computer);
            cout << "*** YOU WIN! You destroyed the enemy fleet! ***\n";
            break;
        }

        // ----- Computer's turn -----
        int crow, ccol;
        ai.chooseShot(player, crow, ccol);
        int csunk;
        int cresult = player.shoot(crow, ccol, csunk);
        ai.reportResult(player, crow, ccol, cresult);

        if (cresult == 0) {
            cout << "Enemy fired at " << cellName(crow, ccol) << " ... MISS.\n";
        } else if (cresult == 1) {
            cout << "Enemy fired at " << cellName(crow, ccol) << " ... HIT!\n";
        } else {
            cout << "Enemy fired at " << cellName(crow, ccol) << " ... HIT! They sunk your "
                 << SHIP_NAME[csunk] << "!\n";
        }

        if (player.allSunk()) {
            showBoards(player, computer);
            cout << "*** YOU LOSE! The enemy sank your whole fleet. ***\n";
            break;
        }
    }

    return 0;
}
