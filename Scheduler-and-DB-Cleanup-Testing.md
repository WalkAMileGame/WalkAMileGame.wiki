 # Testing Guide for scheduler and database clean up

  ## 1. Automated Unit Tests (Run this first)

  Install dependencies and run tests:  
  `poetry install --no-root`  
  `poetry run invoke test --backend`

  This runs:
  - backend_cleanup_test.py: Tests cleanup function logic, query structure, error handling, logging
  - backend_scheduler_test.py: Tests scheduler integration, startup/shutdown behavior

  Expected output: All tests should pass, showing that:
  - Old games (3+ hours) are identified correctly
  - Query uses proper MongoDB syntax
  - Exceptions are handled gracefully
  - Scheduler is configured with 2-hour intervals

  ---
  ## 2. Manual Testing with Real Database (Optional but recommended)

  This tests the cleanup with actual database operations:

  `poetry run python3 -m backend.manual_tests.manual_cleanup_test
`

  What it does:
  1. Connects to your real MongoDB database
  2. Creates 6 test rooms with codes like TEST_NEW, TEST_1HR, TEST_3HR, etc.
  3. Runs the cleanup function
  4. Verifies that only rooms ≥3 hours old were deleted
  5. Cleans up all test data

  Expected output:  
  MANUAL CLEANUP TEST  

  ===========================================================
  1. Initializing database...
  2. Cleaning up existing test rooms...
  3. Creating test rooms...
     Created room 'TEST_NEW' with game_started_at: None
     Created room 'TEST_1HR' with game_started_at: 2025-11-30T...
     ...
  4. Rooms BEFORE cleanup:
     Total rooms: 6
  5. Running cleanup...
     Deleted 3 room(s)
  6. Rooms AFTER cleanup:
     Total rooms: 3
  7. Verification:
     ✓ Correctly deleted 3 old rooms
     ✓ Correctly kept 3 recent rooms
     ✓ Room TEST_NEW correctly kept
     ✓ Room TEST_1HR correctly kept
     ✓ Room TEST_2HR correctly kept
  8. Cleaning up test data...
  TEST COMPLETE

  ---
  ## 3. Testing the Scheduler in Production

  After deploying, verify the scheduler is working:

  Start your server:  
  `poetry run uvicorn backend.main:app --reload`

  Check logs for these messages:  
  INFO - Scheduler started: cleanup runs every 2 hours  
  INFO - Created index on game_started_at field

  After 2 hours, you should see:  
  INFO - Cleaned up X old game room(s)  
  or  
  DEBUG - No old game rooms to clean up

  ---
  ## Summary

  There are now 3 test files:

  1. `backend/backend_tests/backend_cleanup_test.py` - Unit tests for cleanup function
  2. `backend/backend_tests/backend_scheduler_test.py` - Integration tests for scheduler
  3. `backend/manual_tests/manual_cleanup_test.py` - Manual testing script with real DB

  Run them in order:
  1. First: `poetry run invoke test --backend` (automated)
  2. Then: `poetry run python3 -m backend.manual_tests.manual_cleanup_test
` (manual verification)
  3. Finally: Deploy and check server logs (production monitoring)
