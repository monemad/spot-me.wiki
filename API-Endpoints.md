# Users:

**POST** `/api/users/`

> Creates a new user

**GET** `/api/users/`

> Gets all users

**GET** `/api/users/:userId/`

> Gets a user by ID

**PUT** `/api/users/:userId/`

> Updates a user by ID

**GET** `/api/users/:userId/friends/`

> Gets all friends of a user

**GET** `/api/users/:userId/payments/`

> Gets all payments sent from/to the user

**GET** `/api/users/:userId/transfers/`

> Gets all transfers for a user


# Friends:

**POST** `/api/friends/`

> Creates a new friendship

**PUT** `/api/friends/:friendId/`

> Updates a friendship (whether or not friendship is confirmed by other user)

**DELETE** `/api/friends/:friendId/`

> Deletes a friendship by ID


# Payments:

**POST** `/api/payments/`

> Creates a new payment

**GET** `/api/payments/:paymentId/`

> Gets a payment by ID

**PUT** `/api/payments/:paymentId/`

> Updates a payment by ID (update fulfillment status)


# Transfers:

**POST** `/api/transfers/`

> Creates a new transfer

**GET** `/api/transfers/:transferId/`

> Gets a transfer by ID