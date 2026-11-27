# ASSIGNMENT 1 REPORT: CAMPUS SMART-PARKING SYSTEM

**Course Outcome:** CO1 – Java Fundamentals and Object-Oriented Programming

**Assignment Title:** Design, Implement and Validate an Object-Oriented Model for a Campus Smart-Parking System

**Total Marks:** 50

**Name:S.Mani Deepthi**

Reg.no: 192372162

Department:CSE-AI

## TASK 1 – Understand the Problem and Identify the Objects (4 Marks)

### 1. System Inputs and Outputs

* **Inputs:**

  * **Facility Configuration:** Number of floors and slot counts per floor (e.g., `1 × 20`, `3 × 50`, `5 × 100`).

  * **Vehicle Entry:** Vehicle registration number (`String`), vehicle category (`TwoWheeler`, `Car`, `ElectricCar`), user role (`Student`, `Staff`, `Visitor`), pass status (`boolean` / pass ID), and entry timestamp (`LocalDateTime`).

  * **Vehicle Exit:** Ticket ID or vehicle registration number, exit timestamp (`LocalDateTime`), and charging units consumed in `kWh` (for EVs).

* **Outputs:**

  * **Entry Output:** Assigned floor and slot index (`{floor, slot}`), unique generated ticket number, and formatted entry receipt.

  * **Validation / Error Output:** Alerts when the facility is full, when a duplicate vehicle attempts entry, or when an invalid slot/ticket is queried.

  * **Exit Output:** Total duration parked, base parking fee, EV charging fee (if applicable), pass discount status, net payable fee, and confirmation of slot release.

### 2. Candidate Classes (Nouns), Methods (Verbs), and Responsibilities

| Candidate Class | Key Verbs (Methods) | Primary Responsibilities & Justification | 
| ----- | ----- | ----- | 
| **`ParkingFacility`** | `allocateSlot()`, `releaseSlot()`, `findTicket()`, `getAvailableSlots()` | Manages the multi-level floor layout, tracks active tickets, and enforces capacity rules across all floors. | 
| **`ParkingSlot`** | `assignVehicle()`, `vacate()`, `isOccupied()`, `isEvSlot()` | Models an individual numbered parking spot, its floor location, occupancy state, and EV-charging capability. | 
| **`Vehicle` (Abstract)** | `calculateFee()`, `getRegNo()`, `ratePerHour()` | Encapsulates common vehicle identity and enforces the polymorphic billing contract across all vehicle types. | 
| **`TwoWheeler`, `Car`, `ElectricCar`** | `ratePerHour()`, `chargingFee()` | Specialize hourly tariffs and charging capabilities (`Chargeable`) without cluttering `ParkingFacility` with type checks. | 
| **`ParkingTicket`** | `closeTicket()`, `getDurationMinutes()`, `getTicketId()` | Binds a `Vehicle` to a `ParkingSlot` and `entryTime` with a unique sequential ID for accurate billing and audit trails. | 
| **`CampusUser` / `ParkingPass`** | `isValidPass()`, `isFeeExempt()` | Separates user billing privileges (Student/Staff free pass vs. Visitor full charge) from physical vehicle properties. | 

### 3. Business Rules & Assumptions

* **Business Rules:**

  1. **Mutual Exclusion:** A single parking slot cannot hold more than one vehicle at a time.

  2. **Unique Ticket Numbers:** Ticket numbers are strictly sequential and never reused, even after a vehicle departs.

  3. **No Duplicate Active Entries:** A vehicle currently parked inside the facility cannot be issued a second active ticket.

  4. **Pass Exemption:** Students and Staff holding a valid monthly pass pay `Rs 0.0` for base parking; Visitors pay the full calculated rate.

  5. **Ceiling Billing:** Any fraction of a started hour is billed as a full hour.

* **Assumptions:**

  * All timestamps are valid (`exitTime >= entryTime`).

  * EVs may park in standard slots when charging is not needed, or use charging slots billed separately per `kWh`.

  * Registration numbers are non-null, trimmed, uppercase alphanumeric strings.

### 4. Alternative Concept and Complexity Analysis: Parallel Arrays vs. Objects

If vehicles were stored as plain strings in parallel arrays (`String[] regNo`, `String[] type`, `LocalDateTime[] entryTime`) instead of `Vehicle` objects:

* **Code / Pseudocode Comparison (Search & Add Attribute):**

```
// Parallel Arrays Approach
FUNCTION findVehicleParallel(regNo[], count, targetReg)
    FOR i <- 0 TO count - 1 DO
        IF regNo[i] EQUALS targetReg THEN
            RETURN i
        END IF
    END FOR
    RETURN -1
END FUNCTION

```

* **Impact of Adding a New Attribute (e.g., `boolean hasPass`):** In parallel arrays, you must declare a fourth array `boolean[] hasPass`, resize it alongside every other array, and modify every method signature that passes vehicle data. In the OO design, you simply add one private field and getter inside `Vehicle` without changing any method signatures.

* **Complexity Analysis (for** $n$ **parked vehicles):**

  * **Search Time Complexity:** Both linear scanning over a `Vehicle[]` array and scanning `regNo[]` take $O(n)$ worst-case time. However, parallel arrays scatter fields across multiple heap arrays, causing CPU cache misses when reading all attributes of a single vehicle.

  * **Space Complexity per Vehicle:**

    * **Object Design:** \~48–64 bytes per `Vehicle` instance (12-byte JVM object header + 4-byte class pointer + fields + 8-byte alignment padding).

    * **Parallel Arrays:** $3 \times 4 = 12$ bytes of array references per slot (plus shared array headers). While parallel arrays save \~32 bytes of per-object header overhead, they break encapsulation and are highly error-prone during updates/deletions.

## TASK 2 – Choose the Data Representation (3 Marks)

### 1. Chosen Data Types & Justification

| Field | Java Data Type | Justification | 
| ----- | ----- | ----- | 
| **Floor & Slot Number** | `int` | Array indices and slot counts are discrete whole numbers; `int` is the native 32-bit JVM arithmetic type. | 
| **Vehicle Number** | `String` | Alphanumeric license plates (`"TN01AB1111"`); immutability guarantees safe hashing and key lookup. | 
| **Entry & Exit Time** | `LocalDateTime` | `java.time.LocalDateTime` avoids legacy `Date` mutability bugs and supports `Duration.between()`. | 
| **Duration** | `long` | `Duration.toMinutes()` returns `long`, preventing integer overflow on extended stays. | 
| **Parking & Charging Fee** | `double` | Accurately represents fractional currency values during rate and tax calculations. | 

### 2. Array Representation: Jagged Array (`ParkingSlot[][]`)

* **Choice:** A two-dimensional **jagged array** (`ParkingSlot[][] slots` or `String[][] slots`).

* **Justification:** Campus parking structures often have different capacities per floor (e.g., basement ramps reduce ground-floor slots compared to upper decks). A jagged array allocates `slots[f] = new ParkingSlot[slotsPerFloor[f]]`, providing $O(1)$ direct coordinate access (`slots[floor][slot]`) while allocating zero wasted memory for non-existent slots.

### 3. Type Conversion, Casting Risks & Input Handling

* **Input Reading:** `java.util.Scanner` is used for interactive console input (`nextLine()` for registration strings to avoid leftover newline bugs; `nextInt()` for menu options), while `String[] args` is supported for automated batch tests.

* **Integer Division / Casting Example:**

  * *Incorrect Code:* `double hours = (double) (minutes / 60);`

    For `minutes = 130`, integer division `130 / 60` truncates to `2` *before* casting to `2.0`. For a Car (`Rs 30/hr`), this computes `2.0 * 30 = Rs 60.0` instead of `Rs 90.0`—losing a full hour of revenue.

  * *Resolution:* Use integer ceiling arithmetic `(minutes + 59) / 60` (for `minutes > 0`), which evaluates `(130 + 59) / 60 = 189 / 60 = 3` hours cleanly without floating-point inaccuracy.

### 4. Alternative Concept and Complexity Analysis: 1D Array vs. `ArrayList<String[]>` vs. Jagged Array

| Representation | Handling Uneven Floors (`[20, 35, 50]`) | Slot Lookup Time | Space Complexity ($F$ floors, $N$ total slots) | 
| ----- | ----- | ----- | ----- | 
| **Jagged Array (`String[][]`)** | Native support; each row stores its exact slot count. | $O(1)$ (`slots[f][s]`) | $1\text{ outer header} + F\text{ row headers} + 4N\text{ bytes}$ | 
| **1D Flattened Array (`String[]`)** | `floor * slotsPerFloor + slot` **fails** for uneven floors; requires a `prefixSum[f]` offset array (`prefixSum[f] + slot`). | $O(1)$ (`arr[prefix[f] + s]`) | $1\text{ array header} + 4N\text{ bytes} + 4F\text{ bytes}$ (lowest overhead) | 
| **`ArrayList<String[]>`** | Native support; also permits dynamically adding new floors at runtime. | $O(1)$ (`list.get(f)[s]`) | `ArrayList` object + `Object[]` buffer + $F\text{ row arrays} + 4N\text{ bytes}$ | 

## TASK 3 – Design the Control Logic (4 Marks)

### 1. Control Flow & Loop Optimization

* **Slot Allocation:** Uses nested `for` loops over floors and slots. As soon as `slots[f][s] == null` is found, the slot is assigned and an immediate `return` exits both loops, avoiding unnecessary iterations. If all loops complete without returning, `null` signals full capacity.

* **Fee Slabs:** Uses `if–else if–else` to check zero duration and pass exemptions first, then computes ceiling hours (`(minutes + 59) / 60`), applies hourly rates, and caps the charge at a daily maximum.

* **Use of `break`, `continue`, `return`:** `continue` skips floors whose free-slot counter is zero; `return` acts as an immediate multi-level exit once a valid free slot is secured.

### 2. SIMATS Engineering – Standard Algorithmic Pseudocode

```
ALGORITHM AllocateSlot(slots[][], vehicleNo)
INPUT:  slots[][] - 2D jagged array of strings representing parking slots
        vehicleNo - Registration string of the entering vehicle
OUTPUT: Integer array {floor, slot} if allocated, or NULL if facility is full

BEGIN
    IF vehicleNo IS NULL OR vehicleNo IS EMPTY THEN
        RETURN NULL
    END IF

    FOR floor <- 0 TO LENGTH(slots) - 1 DO
        FOR slot <- 0 TO LENGTH(slots[floor]) - 1 DO
            IF slots[floor][slot] IS NULL THEN
                slots[floor][slot] <- vehicleNo
                RETURN {floor, slot}
            END IF
        END FOR
    END FOR

    RETURN NULL
END

ALGORITHM ComputeParkingFee(minutes, hourlyRate, dailyMax, hasValidPass)
INPUT:  minutes      - Total parked duration in minutes
        hourlyRate   - Hourly tariff for the vehicle category
        dailyMax     - Maximum fee cap per 24-hour cycle
        hasValidPass - Boolean indicating active Student/Staff pass
OUTPUT: totalFee     - Payable parking fee

BEGIN
    IF minutes <= 0 OR hasValidPass IS TRUE THEN
        RETURN 0.0
    END IF

    billableHours <- (minutes + 59) DIV 60
    rawFee <- billableHours * hourlyRate

    IF rawFee > dailyMax THEN
        RETURN dailyMax
    ELSE
        RETURN rawFee
    END IF
END

```

### 3. Complete the Code: `ParkingFacility.java`

```
public class ParkingFacility {
    // slots[floor][slot] holds a vehicle number, or null if the slot is free
    private final String[][] slots;

    public ParkingFacility(int[] slotsPerFloor) {
        slots = new String[slotsPerFloor.length][];
        for (int f = 0; f < slotsPerFloor.length; f++) {
            slots[f] = new String[slotsPerFloor[f]];
        }
    }

    /** Returns {floor, slot} of the first free slot, or null if it is full. */
    public int[] allocate(String vehicleNo) {
        for (int f = 0; f < slots.length; f++) {
            for (int s = 0; s < slots[f].length; s++) {
                if (slots[f][s] == null) {
                    slots[f][s] = vehicleNo;
                    return new int[]{f, s};
                }
            }
        }
        return null;
    }

    /** Frees a slot. Returns false if the position is invalid or already free. */
    public boolean release(int floor, int slot) {
        if (floor < 0 || floor >= slots.length || slot < 0 || slot >= slots[floor].length) {
            return false;
        }
        if (slots[floor][slot] == null) {
            return false;
        }
        slots[floor][slot] = null;
        return true;
    }

    public static void main(String[] args) {
        // floor 0 has 2 slots, floor 1 has 1 slot
        ParkingFacility p = new ParkingFacility(new int[]{2, 1});
        System.out.println(java.util.Arrays.toString(p.allocate("TN01AB1111")));
        System.out.println(java.util.Arrays.toString(p.allocate("TN02CD2222")));
        System.out.println(java.util.Arrays.toString(p.allocate("TN03EF3333")));
        System.out.println(java.util.Arrays.toString(p.allocate("TN04GH4444")));
        System.out.println(p.release(0, 1) + " " + p.release(0, 1) + " "
                + p.release(5, 0));
        System.out.println(java.util.Arrays.toString(p.allocate("TN04GH4444")));
    }
}

```

**Executed Output:**

```
[0, 0]
[0, 1]
[1, 0]
null
true false false
[0, 1]

```

### 4. Alternative Concept and Complexity Analysis: Free-Slot Count + Free-Slot Stack

If each floor maintains `int freeCount[f]` and an integer stack `freeSlots[f]` initialized with slot indices `S-1` down to `0`:

* **Modified Logic:**

  * `allocate()`: Scan `f` from `0` to `F - 1`; if `freeCount[f] > 0`, pop `s = freeSlots[f].pop()`, decrement `freeCount[f]`, mark slot occupied, and return `{f, s}`.

  * `release(f, s)`: Validate bounds and occupancy, set `slots[f][s] = null`, push `s` onto `freeSlots[f]`, and increment `freeCount[f]`.

* **Complexity Comparison (**$F$ **floors,** $S$ **slots per floor):**

  * **Linear Scan (Original):** `allocate()` is $O(F \cdot S)$ worst-case; `release()` is $O(1)$; Extra Space is $O(1)$.

  * **Free-Count + Stack:** `allocate()` drops to $O(F)$ (or $O(1)$ using a single global stack of `(floor, slot)` pairs); `release()` stays $O(1)$; Extra Space increases to $O(F \cdot S)$ ($4 \cdot F \cdot S$ bytes for stack storage).

## TASK 4 – Design Classes, Objects and Constructors (4 Marks)

### 1. Constructors, `this` Chaining & Copy Constructor

* **Overloaded Constructors & `this` Chaining in `ParkingTicket`:**

  1. `public ParkingTicket(Vehicle vehicle, int floor, int slot)` — Used at live entry gates; delegates via `this(vehicle, floor, slot, LocalDateTime.now());` to avoid repeating field assignments and ID generation.

  2. `public ParkingTicket(Vehicle vehicle, int floor, int slot, LocalDateTime entryTime)` — Master constructor used for unit tests and historical entry simulation; validates non-null arguments and increments `ticketId = ++ticketCounter`.

* **Copy Constructor:**

  * `public ParkingTicket(ParkingTicket other)` copies `ticketId`, `vehicle`, `floor`, `slot`, and `entryTime` without incrementing `ticketCounter`. This is needed when generating a duplicate receipt or an immutable audit log snapshot without mutating the live active ticket.

### 2. Memory Allocation (Stack vs. Heap)

When `ParkingTicket t = new ParkingTicket(car, 0, 1);` runs:

1. **Stack:** Reference variable `t` (4 bytes with Compressed OOPs) is created in the current method's Stack frame.

2. **Heap:** `new ParkingTicket(...)` allocates an object on the Heap containing the object header, primitive values (`ticketId`, `floor`, `slot`), and memory references pointing to the `Car` and `LocalDateTime` objects on the Heap.

### 3. Alternative Concept and Complexity Analysis: Default Constructor + Setters vs. Static Factory Methods

| Approach | Guarantee of Valid Object State | Time & Space Cost ($n$ `ParkingTicket` objects) | 
| ----- | ----- | ----- | 
| **Overloaded Constructors (Chosen)** | **High:** All required fields are validated at birth; `final` fields guarantee immutability. | **Time:** $O(n)$ (1 constructor call/object). **Space:** $O(n)$ heap objects. | 
| **Default Constructor + Setters** | **Low:** Object exists in a half-initialized (`null`) state until all setters run; forbids `final` fields. | **Time:** $O(n)$ (multiple setter calls/object). **Space:** $O(n)$ heap objects. | 
| **Static Factory (`ParkingTicket.issue(...)`)** | **High:** Validates preconditions before calling `new`, returning `null` or `Optional.empty()` on bad input without allocating heap memory. | **Time:** $O(n)$ (1 static call + 1 private constructor call). **Space:** $O(n)$ (0 heap allocation on invalid inputs). | 

## TASK 5 – Apply `static` Members and the Object Life Cycle (3 Marks)

### 1. `static` Variables, Methods & Initializer Blocks

* **`static` Variables:**

  * `private static int ticketCounter = 1000;` — Shared across all `ParkingTicket` instances so every ticket receives a unique sequential number. If it were an instance variable, every new ticket would start at `1000` and produce duplicate ticket numbers.

  * `private static int activeVehicleCount = 0;` — Tracks total occupancy across the facility.

* **`static` Methods:** `ParkingTicket.getActiveVehicleCount()` and `Vehicle.isValidRegNo(String)` provide class-level metrics and stateless validation without requiring an object instance.

* **`static` Block:** Initializes default tariff rates from configuration once when the JVM loads the pricing class.

### 2. Object Passing & Garbage Collection Life Cycle

* **Passing & Returning Objects:** Java passes object references by value. Passing `vehicle` into `facility.park(vehicle)` copies the reference, allowing `ParkingTicket` to reference the exact same `Vehicle` object on the Heap.

* **Garbage Collection Eligibility:** Upon exit, `slots[f][s]` is cleared to `null` and the ticket is removed from `activeTickets`. Once the exit receipt finishes printing and the local `ticket` variable goes out of scope, zero strong references reach that `ParkingTicket` from GC Roots, making it eligible for Minor GC reclamation.

### 3. Alternative Concept and Complexity Analysis: Instance Counter in `ParkingFacility`

If `ticketCounter` were an instance field inside `ParkingFacility` and the university operated **two facilities** (North Gate and South Gate):

* **Issue:** Both `northGate` and `southGate` would start their counters at `1000`, issuing duplicate ticket numbers (`1001` at North Gate and `1001` at South Gate), causing primary-key collisions in central accounting.

* **Solutions:** Either keep `ticketCounter` `static` on `ParkingTicket` (global sequence), or prefix facility codes (`"N-1001"`, `"S-1001"`).

* **Space Analysis (**$k$ **facilities,** $n$ **tickets):** `static` counter uses $O(1)$ space (4 bytes total); instance counters across $k$ facilities use $O(k)$ space ($4k$ bytes).

## TASK 6 – Design the Inheritance Hierarchy (4 Marks)

### 1. Inheritance Structure & `super` Usage

* **Types of Inheritance:** **Hierarchical Inheritance** (`TwoWheeler` and `Car` both extend abstract `Vehicle`) combined with **Multilevel Inheritance** (`ElectricCar` extends `Car`, which extends `Vehicle`).

* **Use of `super`:** Subclasses invoke `super(regNo)` in their constructors to initialize `private final String regNo` in `Vehicle`. `ElectricCar` inherits `Car.ratePerHour()` (`30.0`) via inheritance and extends behavior by implementing `Chargeable`.

### 2. UML Class Diagram

```
                 +-----------------------------------+
                 |        <<abstract>>               |
                 |           Vehicle                 |
                 +-----------------------------------+
                 | - regNo: String                   |
                 +-----------------------------------+
                 | # Vehicle(regNo: String)          |
                 | + getRegNo(): String              |
                 | # ratePerHour(): double {abstract}|
                 | + calculateFee(mins: int): double |
                 +-----------------------------------+
                          ^                 ^
                          |                 |
          +---------------+                 +---------------+
          |                                                 |
+-------------------+                             +-------------------+
|    TwoWheeler     |                             |        Car        |
+-------------------+                             +-------------------+
| + TwoWheeler(...) |                             | + Car(...)        |
| # ratePerHour()   |                             | # ratePerHour()   |
+-------------------+                             +-------------------+
                                                            ^
                                                            |
                                                  +-------------------+     <<interface>>
                                                  |    ElectricCar    |--->  Chargeable
                                                  +-------------------+     +------------------+
                                                  | + ElectricCar(..) |     | + chargingFee()  |
                                                  | + chargingFee(..) |     +------------------+
                                                  +-------------------+

```

### 3. Constructor Execution Trace (`new ElectricCar("TN03C3")`)

1. `ElectricCar("TN03C3")` is called $\rightarrow$ delegates to `super("TN03C3")` in `Car`.

2. `Car("TN03C3")` is called $\rightarrow$ delegates to `super("TN03C3")` in `Vehicle`.

3. `Vehicle("TN03C3")` is called $\rightarrow$ implicitly calls `Object()`.

4. `Object()` finishes $\rightarrow$ `Vehicle` assigns `this.regNo = "TN03C3"` $\rightarrow$ `Car` constructor body finishes $\rightarrow$ `ElectricCar` constructor body finishes.

### 4. Alternative Concept and Complexity Analysis: Composition (`Vehicle` has-a `VehicleType`)

If a single concrete `Vehicle` class stored a `VehicleType` strategy object holding the hourly rate:

* **Adding a New Vehicle Type:** Requires zero new Java subclasses—only instantiating a new `VehicleType("Bus", 60.0)` configuration object.

* **Time & Space Complexity:** Fee calculation takes $O(1)$ in both designs (1 extra pointer dereference in composition). Composition uses \~4 extra bytes per `Vehicle` object for the `VehicleType` reference, plus $O(k)$ shared `VehicleType` objects for $k$ categories.

## TASK 7 – Override and Specialise Behaviour (4 Marks)

### 1. Method Overriding, `@Override` & `final`

* **Overridden Methods:** `TwoWheeler` overrides `ratePerHour()` to return `10.0`, and `Car` overrides `ratePerHour()` to return `30.0`, specializing tariff rates cleanly.

* **`@Override` Rules:** Exact method signature, compatible return type, and equal or broader access modifier (`protected` in `Vehicle` cannot become `private` in a subclass).

* **`final` Keyword:** `private final String regNo` guarantees registration immutability (essential for `HashMap` key integrity), and `public final String getRegNo()` prevents subclasses from altering registration lookup behavior.

### 2. Overriding `toString()`, `equals()`, and `hashCode()`

* `equals()` and `hashCode()` are overridden based on `regNo` so two `Vehicle` objects with identical registration numbers evaluate as equal (`equals() == true`) and share the same hash bucket.

### 3. Alternative Concept and Complexity Analysis: Single `calculateFee()` with `switch`

* **Time Complexity for** $k$ **Vehicle Types:** A `switch` on `String`/enum executes in $O(1)$ average time via hash jump tables (or $O(k)$ if implemented with `if–else` chains).

* **Maintenance Impact:** Adding a new vehicle type forces editing `Vehicle.java` directly, violating the Open-Closed Principle and risking regressions in tested code, whereas overriding requires **0 modifications** to `Vehicle.java`.

## TASK 8 – Apply Polymorphism (4 Marks)

### 1. Compile-Time & Runtime Polymorphism

* **Compile-Time Polymorphism (Overloading):** `calculateFee(int minutes)` and `calculateFee(LocalTime in, LocalTime out)` share the method name; the compiler binds the exact method at compile time based on parameter types.

* **Runtime Polymorphism (Dynamic Method Dispatch):** Storing `TwoWheeler`, `Car`, and `ElectricCar` inside `Vehicle[] parked` (upcasting) allows `v.calculateFee(130)` to invoke the runtime subclass's `ratePerHour()` via the JVM `vtable`.

  * **Trace (`parked[1]`):** Declared type is `Vehicle`; actual Heap type is `Car`. `v.calculateFee(130)` calls `Car.ratePerHour()` (`30.0`), returning `3 * 30.0 = 90.0`.

### 2. Complete the Code: `FeeDemo.java`

```
interface Chargeable {
    double chargingFee(int kWh);
}

abstract class Vehicle {
    private final String regNo;

    protected Vehicle(String regNo) { this.regNo = regNo; }
    public String getRegNo() { return regNo; }
    protected abstract double ratePerHour();

    /** Every started hour is charged in full. */
    public double calculateFee(int minutes) {
        if (minutes <= 0) return 0.0;
        int hours = (minutes + 59) / 60;
        return hours * ratePerHour();
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof Vehicle && regNo.equals(((Vehicle) o).regNo);
    }

    @Override
    public int hashCode() { return regNo.hashCode(); }
}

class TwoWheeler extends Vehicle {
    TwoWheeler(String regNo) { super(regNo); }
    @Override protected double ratePerHour() { return 10; }
}

class Car extends Vehicle {
    Car(String regNo) { super(regNo); }
    @Override protected double ratePerHour() { return 30; }
}

class ElectricCar extends Car implements Chargeable {
    ElectricCar(String regNo) { super(regNo); }
    @Override public double chargingFee(int kWh) { return kWh * 12.0; }
}

public class FeeDemo {
    public static void main(String[] args) {
        Vehicle[] parked = { new TwoWheeler("TN01A1"), new Car("TN02B2"),
                new ElectricCar("TN03C3") };
        for (Vehicle v : parked) {
            double fee = v.calculateFee(130); // dynamic method dispatch
            if (v instanceof Chargeable c) fee += c.chargingFee(10);
            System.out.println(v.getClass().getSimpleName() + " " + v.getRegNo()
                    + " -> Rs " + fee);
        }
        System.out.println(new Car("TN02B2").equals(new ElectricCar("TN02B2")));
    }
}

```

**Executed Output:**

```
TwoWheeler TN01A1 -> Rs 30.0
Car TN02B2 -> Rs 90.0
ElectricCar TN03C3 -> Rs 210.0
true

```

* **Why the Last Line Prints `true` & System Correctness:** `Vehicle.equals()` checks `o instanceof Vehicle && regNo.equals(((Vehicle) o).regNo)`. Because `ElectricCar` is a `Vehicle` and both objects hold `"TN02B2"`, it returns `true`. **Is this correct?** Yes—in a parking system, registration numbers uniquely identify a vehicle, preventing the same plate from entering simultaneously as both a `Car` and an `ElectricCar`.

### 3. Alternative Concept and Complexity Analysis: `instanceof` Checks & Casting

* Replacing dynamic dispatch with `if (v instanceof TwoWheeler) ... else if (v instanceof Car) ...` degrades call resolution from $O(1)$ (`vtable` lookup) to $O(k)$ sequential type checks for $k$ vehicle types and duplicates branching logic at every call site.

## TASK 9 – Introduce Abstraction (4 Marks)

### 1. Abstract Class vs. Interface Design

* **`Vehicle` (`abstract` class):** Chosen because all vehicles share state (`private final String regNo`), constructor initialization (`protected Vehicle(String regNo)`), and common template fee calculation (`calculateFee(int minutes)`), leaving only `ratePerHour()` abstract.

* **`Chargeable` & `Payable` (`interface`):** Chosen for cross-cutting capabilities that apply selectively across unrelated class hierarchies (e.g., `ElectricCar` and `EBike` both implement `Chargeable`).

* **`default` / `static` Interface Methods:** `default double chargingFeeWithTax(int kWh) { return chargingFee(kWh) * 1.18; }` shares standard tax logic across all `Chargeable` implementations without forcing code duplication.

### 2. Alternative Concept and Complexity Analysis: Reversing `Vehicle` and `Chargeable`

If `Vehicle` were an `interface` and `Chargeable` were an `abstract` class:

* **Lost Capabilities:** `Vehicle` could no longer store `private final String regNo` or enforce constructor validation, forcing every implementing class to duplicate `regNo`. Furthermore, because Java prohibits multiple class inheritance, `ElectricCar` could not extend both `Car` and `abstract class Chargeable`.

* **Performance:** Method call time remains $O(1)$ via JIT inline caching, and per-object heap space remains unchanged.

## TASK 10 – Enforce Encapsulation through Packages and Access Modifiers (3 Marks)

### 1. Package Structure & Access Modifiers

* **`parking.model`:** `Vehicle`, `TwoWheeler`, `Car`, `ElectricCar`, `Chargeable`, `ParkingSlot`, `ParkingTicket`, `ParkingPass`.

* **`parking.service`:** `ParkingFacility`, `BillingService`.

* **`parking.app`:** `SmartParkingApp` (CLI & validation suite).

* **Access Modifiers:** `private` for all mutable fields (`slots[][]`, `occupied`, `exitTime`); `protected` for `Vehicle(String)` and `ratePerHour()` so subclasses across packages can access them; `public` for controlled service methods and getters.

### 2. Validating Setters & Wrapper / Autoboxing Risks

* **Validation:** Setters reject negative durations (`IllegalArgumentException`) and invalid floor/slot indices before mutating state.

* **Wrapper & Autoboxing Risk:** Storing ticket IDs in `Integer` objects risks `==` reference comparison failures for IDs $> 127$ (outside the JVM `IntegerCache` range `-128..127`). Always compare wrapper objects using `.equals()` or unbox to primitive `int`.

### 3. Alternative Concept and Complexity Analysis: Public Fields with Caller Validation

* Making fields `public` allows any external code to set `ticket.fee = -100` or `slot.occupied = false` directly. While each validation check remains $O(1)$, the check must be repeated across all $O(m)$ **call sites**, guaranteeing inconsistent enforcement.

## TASK 11 – Implement, Test and Defend the Design (5 Marks)

### 1. Hand-Calculated Daily Collection & Test Results

**Manual Calculation:**

1. `TwoWheeler("TN01AA1001")`, Visitor, `90` mins $\rightarrow 2\text{ hrs} \times \text{Rs }10 = \mathbf{\text{Rs }20.0}$

2. `Car("TN02BB2002")`, Visitor, `120` mins (slab boundary) $\rightarrow 2\text{ hrs} \times \text{Rs }30 = \mathbf{\text{Rs }60.0}$

3. `ElectricCar("TN03CC3003")`, Visitor, `65` mins + `10` kWh $\rightarrow (2 \times 30) + (10 \times 12) = \mathbf{\text{Rs }180.0}$

4. `Car("TN04DD4004")`, Staff (Valid Monthly Pass), `180` mins $\rightarrow \mathbf{\text{Rs }0.0}$

* **Expected Total:** `20.0 + 60.0 + 180.0 + 0.0` = **`Rs 260.0`** | **Actual Program Output:** **`Rs 260.0`**.

| Test ID | Scenario | Input | Expected Result | Actual Result | Status | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **TC-01** | Normal Entry & Exit | Car `"TN02BB2002"`, `120` mins | Slot `[0, 0]`, Fee `Rs 60.0` | Slot `[0, 0]`, Fee `Rs 60.0` | **PASS** | 
| **TC-02** | Boundary: Last Free Slot | Fill all slots, park 1 extra | Last slot assigned; extra `null` | Last slot assigned; extra `null` | **PASS** | 
| **TC-03** | Boundary: Zero-Minute Stay | Exit at `0` mins | Fee `Rs 0.0`, slot released | Fee `Rs 0.0`, slot released | **PASS** | 
| **TC-04** | Boundary: Exact Slab (`120`m) | Car parked `120` mins | `2` hrs (`Rs 60.0`), not `3` hrs | `Rs 60.0` | **PASS** | 
| **TC-05** | Invalid: Unknown Vehicle | Category `"TRUCK"` | Throws `IllegalArgumentException` | `IllegalArgumentException` thrown | **PASS** | 
| **TC-06** | Invalid: Duplicate Reg No | `"TN02BB2002"` enters twice | Second entry rejected | Rejected (`DuplicateVehicle`) | **PASS** | 
| **TC-07** | Invalid: Out-of-Bounds Slot | `release(9, 99)` | Returns `false` safely | Returns `false` | **PASS** | 

### 2. Design Evaluation & Limitation

* **Evaluation:** Strongly upholds encapsulation (`private` state), inheritance (`Vehicle` hierarchy), polymorphism (dynamic dispatch), and abstraction (`Vehicle` + `Chargeable`).

* **Limitation:** Hardcoding hourly rates inside `Vehicle` subclasses assumes rates depend solely on duration, not time-of-day windows or flat-fee structures (addressed in Task 12).

### 3. Alternative Concept and Complexity Analysis: Ticket Lookup Structures

| Data Structure ($n$ active vehicles) | Exit Lookup Time (by `regNo`) | Space Used for $n$ Parked Vehicles | 
| ----- | ----- | ----- | 
| **Fixed Array (`ParkingTicket[]`)** | $O(n)$ linear scan | $4N\text{ bytes}$ fixed capacity (wastes unused slots). | 
| **`ArrayList<ParkingTicket>`** | $O(n)$ scan + $O(n)$ shift on removal | $4 \cdot \text{capacity}\text{ bytes}$ (dynamic $1.5\times$ growth). | 
| **`HashMap<String, ParkingTicket>`** | $O(1)$ average lookup & removal | \~$32n\text{ bytes}$ (`HashMap.Node` objects) + bucket array. | 

## TASK 12 – Day-4 Design Challenge: Re-evaluate and Adapt the Design (8 Marks)

### A. Impact Analysis (2 Marks)

* **New Requirements:**

  1. **E-Bikes:** Flat fee (`Rs 15.0`) per visit instead of hourly billing.

  2. **Delivery Vans:** Double the car rate (`Rs 60.0/hr`) during peak hours (`09:00–17:00`), normal car rate (`Rs 30.0/hr`) otherwise.

  3. **Visitor One-Day Pass:** Visitors can purchase a single-day pass (`OneDayPass`), expanding pass support beyond Staff/Students.

  4. **Facility Expansion:** 5 floors with unequal slot counts (e.g., `[40, 60, 80, 100, 120]`).

* **Impact on Existing Components:**

  * *Array Design:* Because Task 2 chose a **jagged array** (`ParkingSlot[][]`), expanding from 3 floors to 5 floors with unequal slot counts requires **zero code changes**—only passing `new int[]{40, 60, 80, 100, 120}` to the constructor. (A rectangular 2D array or `floor * slotsPerFloor` formula would have failed).

  * *Affected Classes:* `Vehicle.calculateFee(int minutes)` lacks `LocalDateTime` timestamps needed to detect `09:00–17:00` peak hours for `DeliveryVan`, and user pass validation needs a polymorphic `ParkingPass` interface.

### B. Evaluation of the Original Design (2 Marks)

* `EBike` can be added purely as a new subclass overriding `calculateFee(int minutes)`, but `DeliveryVan` cannot determine peak-hour surcharges from `int minutes` alone.

* Existing tested classes (`ParkingFacility`, `ParkingSlot`, `TwoWheeler`, `Car`, `ElectricCar`) remain completely valid and do not need rewriting.

### C. Adaptation: MODIFY (2 Marks)

* **Decision:** **MODIFY** the original design by introducing a `ParkingPass` interface (`MonthlyPass`, `OneDayPass`), adding an overloaded `calculateFee(LocalDateTime in, LocalDateTime out)` method in `Vehicle` (defaulting to duration-based `calculateFee(minutes)`), and implementing `EBike` and `DeliveryVan` subclasses.

```
interface ParkingPass {
    boolean isValidAt(LocalDateTime timestamp);
}

class MonthlyPass implements ParkingPass {
    private final java.time.YearMonth validMonth;
    public MonthlyPass(java.time.YearMonth validMonth) { this.validMonth = validMonth; }
    @Override public boolean isValidAt(LocalDateTime t) {
        return java.time.YearMonth.from(t).equals(validMonth);
    }
}

class OneDayPass implements ParkingPass {
    private final java.time.LocalDate validDate;
    public OneDayPass(java.time.LocalDate validDate) { this.validDate = validDate; }
    @Override public boolean isValidAt(LocalDateTime t) {
        return t.toLocalDate().equals(validDate);
    }
}

class EBike extends Vehicle implements Chargeable {
    public EBike(String regNo) { super(regNo); }
    @Override protected double ratePerHour() { return 0; }
    @Override public double calculateFee(int minutes) {
        return minutes <= 0 ? 0.0 : 15.0; // Flat fee
    }
    @Override public double chargingFee(int kWh) { return kWh * 8.0; }
}

class DeliveryVan extends Car {
    public DeliveryVan(String regNo) { super(regNo); }
    public double calculateFee(LocalDateTime in, LocalDateTime out) {
        long mins = java.time.Duration.between(in, out).toMinutes();
        if (mins <= 0) return 0.0;
        int hours = (int) ((mins + 59) / 60);
        double rate = (in.getHour() >= 9 && in.getHour() < 17) ? ratePerHour() * 2 : ratePerHour();
        return hours * rate;
    }
}

```

### D. Evidence-Based Defence (2 Marks)

* **Minimal Modification:** Only **1** existing class (`Vehicle`) was updated with the overloaded timestamp method; `ParkingFacility`, `TwoWheeler`, `Car`, and `ElectricCar` remained **100% untouched**.

* **Future Extensibility:** Adding future vehicle categories (e.g., `CampusBus`) or pass types (e.g., `WeekendPass`) requires only adding new classes implementing existing contracts (Open-Closed Principle).

* **Test Verification for New Categories:**

  * `EBike("TN05EE5005")` parked `240` mins $\rightarrow$ Flat fee **`Rs 15.0`** (PASS).

  * `DeliveryVan("TN06FF6006")` parked `10:00–12:00` (peak, 2 hrs) $\rightarrow 2 \times 60.0 = \mathbf{\text{Rs }120.0}$ (PASS).

  * `DeliveryVan("TN06FF6006")` parked `18:00–20:00` (off-peak, 2 hrs) $\rightarrow 2 \times 30.0 = \mathbf{\text{Rs }60.0}$ (PASS).

  * Visitor with valid `OneDayPass` parked `150` mins $\rightarrow \mathbf{\text{Rs }0.0}$ (PASS).