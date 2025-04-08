## Roadmap

#### Getting started
- [x] Typesense, backend and frontend dockers.
- [x] Upload and search routes.
- [x] Set up test framework and first tests.
- [x] Add pagination to handle large result sets. Typesense supports pagination via the page and per_page parameters.
- [x] Improve error handling in the frontend to display user-friendly error messages.
- [x] Add CSS to make the frontend more visually appealing.
- [x] Refactoring (1)
- [x] Improve the dockers' robustness.

#### Testing
- [ ] A test helper function to handle HTML-encoded assertions
- [ ] Document the expected error message formats in API specs
- [ ] Set up test logging to capture full responses when debugging failures

#### Expanding search capabilities
- [ ] Relevancy ranking.
- [ ] Adding filters to narrow down search results (e.g., filter by organisation or license).
- [ ] Using Typesense's highlighting feature to highlight search terms in the results.
- [ ] Facets.

#### Engineering
- [ ] Initial production (the one to throw away).
- [ ] Refactoring (2)
- [ ] Deploy the application to Hetzner (2nd).
- [ ] Consider scaling Typesense horizontally by adding more nodes to the cluster.
- [ ] Set up regular backups of the Typesense data directory to ensure data safety.
- [ ] Add monitoring and alerting for Typesense to track performance and detect issues early.
- [ ] Implement a blue-green deployment strategy

#### Further development
- [ ] Add user authentication to restrict access to the upload page.
- [ ] Create a new index page with user authentication.
- [ ] When uploading a `.json` file as index, be able to choose which index to upload to.

