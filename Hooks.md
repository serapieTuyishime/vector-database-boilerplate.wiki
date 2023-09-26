# useTypedDispatch()

store.dispatch(action) method of redux triggers the change of state. the change of the state is of two types in our case; indirect or direct

## Indirect

Example: consider the following line of code

```js
// src\pages\communities\[slug]\challenges\[challenge_id]\submissions\[submission_id].tsx 

dispatch(fetchChallenge({ id: challenge_id as string, relations: ["rubric", "courses", "learning-modules"] }))
```

The `fetchChallenge` function:

```js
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