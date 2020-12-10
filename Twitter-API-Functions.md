TODO:

Based on Object of SearchType, create a Twitter function that fetches posts from the array of Twitter User Ids and pulls the post there.

Let's limit the amount of fetched post per Twitter User. (INITIAL_FETCH = 3)

SearchType {
    id: number,
    title: string,
    twitterUsers?: Array<String>
    subtitle?: string,
}