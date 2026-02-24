What was the bug?

The client did not refresh the OAuth2 token when oauth2_token was a dictionary. The refresh logic only handled None and expired OAuth2Token instances.

Why did it happen?

The conditional logic only checked expiration for OAuth2Token objects and did not treat other types (like dict) as invalid tokens.

Why does your fix solve it?

The updated condition refreshes the token whenever oauth2_token is not an instance of OAuth2Token or when it is expired. This ensures invalid types correctly trigger a refresh.

One realistic edge case not covered

The tests do not explicitly verify behavior when an OAuth2Token instance is expired, although the logic handles it.