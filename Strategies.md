#Methods
## should_long
Purpose: Implement the logic to return True if Algo-weaver should create a buy [[order|orders]], and False otherwise.

## should_modify_long
**Purpose:** Implement the logic to return True if Algo-weaver should modify an existing long position, and False otherwise.

## should_short
**Purpose:** Implement the logic to return True if Algo-weaver should create a sell [[order|orders]], and False otherwise.

## should_modify_short
**Purpose:** Implement the logic to return True if Algo-weaver should modify an existing short position, and False otherwise.

## go_long
**Purpose:** Create and return a long order following should_long returning True

## modify_long
**Purpose:** Create and return an order following should_modify_long returning True

## go_short
**Purpose:** Create and return a short order following __should_short__ returning True

## modify_short
**Purpose:** Create and return an order following should_modify_short returning True
