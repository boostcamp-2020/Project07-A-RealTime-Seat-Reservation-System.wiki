# GraphQL API

## QUERY
~~~
items: [Item]
itemDetail(itemId: ID): Item
scheduleListByMonth(itemId: ID, startDate: ISODate, endDate: ISODate): [Schedule]
bookingListByUserId(userId: ID): [Booking]
~~~

## MUTATION
~~~
createUser(userName: String): [UserResult]
bookItem(userId: ID, item: ItemInput, schedule: ScheduleInput, seats: [SeatInput]): [Booking]
cancelItem(userId: ID, bookingIdL ID): [Booking]
~~~

## Schema
~~~
directive @specifiedBy(url: String!) on SCALAR
type Booking {
  _id: ID
  item: Item
  schedule: Schedule
  seats: [Seat]
}

type Class {
  class: String
  color: String
}

scalar Date

scalar DateTime

type Item {
  _id: ID
  name: String
  startDate: DateTime
  endDate: DateTime
  place: Place
  img: String
  minBookingCount: Int
  maxBookingCount: Int
  prices: [Price]
}

input ItemInput {
  _id: ID
  name: String
  place: PlaceInput
}

type Mutation {
  createUser(userName: String): UserResult
  bookItem(
    userId: ID
    item: ItemInput
    schedule: ScheduleInput
    seats: [SeatInput]
  ): [Booking]
  cancelItem(userId: ID, bookingId: ID): [Booking]
}

type Place {
  name: String
  location: String
}

input PlaceInput {
  name: String
  location: String
}

type Price {
  class: String
  price: Int
}

type Query {
  items: [Item]
  itemDetail(itemId: ID): Item
  scheduleListByMonth(
    itemId: ID
    startDate: String
    endDate: String
  ): [Schedule]
  bookingListByUserId(userId: ID): [Booking]
}

type Schedule {
  _id: ID
  date: DateTime
  seatGroups: [Class]
}

input ScheduleInput {
  _id: ID
  date: DateTime
}

type Seat {
  _id: ID
  name: String
  status: String
  color: String
  class: String
}

input SeatInput {
  _id: ID
  name: String
  class: String
}

type User {
  _id: ID
  userName: String
}

type UserResult {
  result: Boolean
  user: User
}


~~~

