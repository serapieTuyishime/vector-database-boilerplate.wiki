# Services

Services in this project handle the business logic of the states. They: 
* Send requests and receive API responses
* Manipulate API responses where necessary, 
* Chain HTTP requests,
* Dispatch new actions that will now update the state.

```js
// src\pages\communities\[slug]\challenges\[challenge_id]\submissions\[submission_id].tsx 

dispatch(fetchChallenge({ id: challenge_id as string, relations: ["rubric", "courses", "learning-modules"] }))
```

**The fetchChallenge function:** 
<br/>
<br/>
Note that `fetchChallenge` is only a function that initiates the query builder of `findChallengeById`

```js
// src\store\services\communities\challenges\index.ts

export const fetchChallenge = ({ id, relations }: { id: string; relations?: string[] }) =>
  challengeService.endpoints.findChallengeById.initiate({
    id,
    relations: relations || [],
  });

export const challengeService = createApi({
  reducerPath: "challengeService",
  baseQuery: baseQuery(),
  refetchOnMountOrArgChange: true,
  endpoints: (builder) => ({
    findChallengeById: builder.query({
      query: ({ id, relations }) => {
        const params = queryString.stringify({ relations: relations || [] }, { arrayFormat: "bracket" });
        return {
          url: `challenges/${id}?${params}`,
        };
      },
      onQueryStarted: async (_, { dispatch, queryFulfilled }) => {
        const { data } = await queryFulfilled;
        dispatch(setCurrentChallenge(data));
        dispatch(setChallengeSubmission(data.submission));
        return data;
      },
    }),
  }),
});
```
We are leveraging another feature that the service offers, to restructure the response and then dispatch 2 new actions that will update 2 different states. 

# The Slices.
Slices contain reducers that updates the states, they can be wither dispatched from components or other services.

Consider this line found in `src\store\services\user.service.ts`

```js
if (!token) dispatch(clearUserState());
```

And the `clearUserState reducer`

```js
 clearUserState: (state) => {
      state.data = null;
      state.token = null;
    }
```