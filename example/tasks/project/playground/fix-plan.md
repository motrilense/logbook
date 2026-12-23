# Fix plan — flaky login redirect test

Status: DONE (merged in PR #212, 20/20 CI runs green)

1. Confirm timing hypothesis: run `test_login_redirects_to_dashboard` in a 20x loop
   with CPU pinned; compare `time.sleep(1)` vs `time.sleep(3)`.
2. Check session cookie timing in `webapp/app/auth/` to rule out a missing cookie.
3. Replace `time.sleep(1)` in `webapp/tests/e2e/test_login.py:41` with
   `WebDriverWait(driver, 10).until(lambda d: d.current_url.endswith("/dashboard"))`.
4. Grep the e2e suite for other `time.sleep` + `current_url` assertions and report any
   matches for follow-up (`FLAKE-91`), out of scope here.
