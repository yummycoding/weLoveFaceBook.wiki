# Client Side Tests
We use Karma as the client side unit test framework of our project. For detailed information about Karma, visit [here](https://karma-runner.github.io/1.0/index.html).

Test commands: `ng test`

Test with code coverage: `ng test --code-coverage`

Here is an example of using Karma programmatically:

```javascript
import { TestBed, async, inject } from '@angular/core/testing';
import { AuthguardGuard } from './authguard.guard';
import { UserService } from './user.service';
import { MockBackend } from '@angular/http/testing';
import { Http } from '@angular/http';
import { CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';

describe('AuthguardGuard', () => {

  let authguard: AuthguardGuard;
  let next: ActivatedRouteSnapshot;
  let state: RouterStateSnapshot;
  let user: UserService;

  beforeEach(async() => {
    TestBed.configureTestingModule({
      providers: [AuthguardGuard, UserService, { provide: Http, deps: [MockBackend] }]
    }).compileComponents();
  });

  beforeEach(() => {
    authguard = TestBed.get(AuthguardGuard);
    user = TestBed.get(UserService);
  });

  it('be able to hit route when user is logged in', () => {
    user.setUserLoggedIn();
    expect(authguard.canActivate(next, state)).toBe(true);
  });

  it('not be able to hit route when user is not logged in', () => {
    user.setUserLoggedOut();
    expect(authguard.canActivate(next, state)).toBe(false);
  });
});
```
# Code Coverage
Currently we have reached a code coverage of 80.1% on all statements, 60.75% on all branches, 80.95% on all functions and 77.12% on all lines, which will be improved as we continuously maintain and improve the code quality. 