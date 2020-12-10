What kind of states do I need?

1. Text input in the searchbar

2. Selected Artist/Group (onSubmit => sends to the LatestScreen to fetch twitter api data)

SearchType {
        id: number,
        title: string,
        twitterUsers : string[],
        subtitle?: string,
}

TODO: Add twitter function to fetch posts from User Ids


Local
* Suggestions can be local to the Suggestion screen since no where else requires it. It only needs the text input in the Searchbar because SuggestionScreen needs to filter the results
