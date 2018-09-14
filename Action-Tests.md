Below is a code snippet on how to write action tests using moxios library, `caveat` => it seems to work if you are only using axios.

```jsx
import configureMockStore from 'redux-mock-store';
import thunk from 'redux-thunk';
import moxios from 'moxios';
import {
	loginUserSuccessful,
	loginUserError,
	loginRequest,
	loginUser,
} from '../loginActions';
import * as types from '../types';

const middlewares = [thunk];
const mockStore = configureMockStore(middlewares);

describe('User login', () => {
	beforeEach(() => {
		moxios.install();
	});

	afterEach(() => {
		moxios.uninstall();
	});

	it('should successfully login a user with correct payload', () => {
		moxios.wait(() => {
			const request = moxios.requests.mostRecent();
			request.respondWith({
				status: 200,
				response: {},
			});
		});
		const expectedActions = [
			{ type: types.LOGIN_SUCCESS },
		];
		const store = mockStore({ });
		return store.dispatch(loginUser({ name: 'Josiah' })).then(() => {
			// return of async actions
			expect(store.getActions()).toEqual(expectedActions);
		});
	});
});
```