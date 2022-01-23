```
#
directive @admin on FIELD_DEFINITION

#
type Airdrop {
  #
  name: String!

  #
  amount: String!

  #
  value: String!
}

#
type AuthResponse {
  #
  result: AuthResponse_Result!

  #
  authToken: String!
}

#
enum AuthResponse_Result {
  #
  SUCCESS

  #
  AUTHENTICATION_FAILED
}

#
type BasicInfoConnection {
  #
  pageInfo: PageInfo!

  #
  list: [Connect!]!
}

#
type Connect {
  #
  address: String!

  #
  domain: String!

  #
  ens: String!

  #
  avatar: String!

  #
  alias: String!

  #
  namespace: String!

  #
  lastModifiedTime: String!
}

#
type ConnectResponse {
  #
  result: ConnectResponse_Result!
}

#
enum ConnectResponse_Result {
  #
  SUCCESS

  #
  FAILED

  #
  FOLLOWED

  #
  UNFOLLOWED

  #
  INVALID_ADDRESS

  #
  EMPTY_NAMESPACE

  #
  INVALID_SIGNATURE

  #
  INVALID_OPERATION

  #
  SIGNING_KEY_EXPIRED
}

#
type FollowResponse {
  #
  result: FollowResponse_Result!
}

#
enum FollowResponse_Result {
  #
  SUCCESS

  #
  FAILED

  #
  INVALID_ADDRESS

  #
  AUTHENTICATION_FAILED

  #
  EMPTY_NAMESPACE

  #
  FOLLOWED
}

#
type FollowStatus {
  #
  isFollowed: Boolean!

  #
  isFollowing: Boolean!
}

#
enum GenerateSummaryResponse_Result {
  #
  SUCCESS

  #
  FAILED

  #
  INVALID_ADDRESS

  #
  AUTHENTICATION_FAILED
}

#
type GenerateWeb3SummaryResponse {
  #
  result: GenerateSummaryResponse_Result!

  #
  imageUrl: String!
}

#
type GetActivationCodeResponse {
  #
  result: GetActivationCodeResponse_Result!

  #
  code: String!
}

#
enum GetActivationCodeResponse_Result {
  #
  SUCCESS

  #
  INVALID_ADDRESS

  #
  INELIGIBLE

  #
  INSUFFICIENT_CODE
}

#
type GetEligibilityResponse {
  #
  isTwitterVerified: Boolean!

  #
  isFollowerEligible: Boolean!
}

#
type HomePage {
  #
  userCount: Int!

  #
  connectionCount: Int!
}

#
type Mutation {
  #
  generateSummary(
    address: String!
    signature: String!
    imageContent: String!
    source: Source!
  ): GenerateWeb3SummaryResponse!

  #
  auth(address: String!, signature: String!, network: String): AuthResponse!
    @deprecated(
      reason: "auth for centralized authorization is deprecated. To make data verifiable, use RegisterKey instead."
    )

  #
  follow(
    fromAddr: String!
    toAddr: String!
    namespace: String!
    signature: String!
    network: String
    alias: String
  ): FollowResponse!
    @deprecated(
      reason: "follow is deprecated. To make data verifiable, use connect instead."
    )

  #
  unfollow(
    fromAddr: String!
    toAddr: String!
    namespace: String!
    signature: String!
    network: String
  ): UnFollowResponse!
    @deprecated(
      reason: "unfollow is deprecated. To make data verifiable, use disconnect instead."
    )

  #
  setAlias(
    fromAddr: String!
    toAddr: String!
    alias: String!
    namespace: String!
    signature: String!
    network: String
  ): SetAliasResponse!
    @deprecated(
      reason: "setAlias is deprecated. To make data verifiable, use alias instead."
    )

  #
  setProfile(
    address: String!
    avatar: String
    domain: String
    twitter: String
    signature: String!
    network: String!
  ): SetProfileResponse!

  #
  registerKey(input: RegisterKeyInput!): RegisterKeyResponse!

  #
  connect(input: UpdateConnectionInput!): ConnectResponse!

  #
  disconnect(input: UpdateConnectionInput!): ConnectResponse!

  #
  alias(input: UpdateConnectionInput!): ConnectResponse!
}

#
interface Node {
  #
  id: ID!
}

#
type PageInfo {
  #
  startCursor: String!

  #
  endCursor: String!

  #
  hasNextPage: Boolean!

  #
  hasPreviousPage: Boolean!
}

#
scalar Percentage

#
type Popular {
  #
  address: String!

  #
  domain: String!

  #
  ens: String!

  #
  recommendationReason: String!

  #
  followerCount: Int!

  #
  isFollowing: Boolean!

  #
  avatar: String!
}

#
type PopularConnection {
  #
  pageInfo: PageInfo!

  #
  list: [Popular!]!
}

#
type Query {
  #
  web3EOYSummary(address: String!): Web3EOYSummary!

  #
  web3EOYSummaryEligiblity(address: String!): Web3EOYSummaryEligiblity!

  #
  getEligibility(address: String!): GetEligibilityResponse!

  #
  identity(address: String, network: String): UserIdentity!

  #
  recommendations(
    address: String!
    filter: RecommFilter
    network: String
    first: Int
    after: String
  ): RecommendationResponse!

  #
  homePage(network: String): HomePage!

  #
  proof(
    fromAddr: String!
    toAddr: String!
    namespace: String
    network: String
  ): String!

  #
  followStatus(
    fromAddr: String!
    toAddr: String!
    namespace: String
    network: String
  ): FollowStatus

  #
  followingAlias(
    fromAddr: String!
    toAddr: String!
    namespace: String
    network: String
  ): String!

  #
  popular(
    fromAddr: String
    tags: TagsInput!
    network: String
    first: Int
    after: String
  ): PopularConnection!

  #
  featured(fromAddr: String, network: String): [Popular!]!

  #
  rankings(
    fromAddr: String
    first: Int
    after: String
    network: String
  ): RankingResponse!

  #
  activationCode(address: String!): GetActivationCodeResponse!

  #
  allFollowings(address: String!, namespace: String): [Connect!]!
    @deprecated(
      reason: "allFollowings is deprecated. Use identity.followings instead."
    )
}

#
type Ranking {
  #
  address: String!

  #
  domain: String!

  #
  ens: String!

  #
  followerCount: Int!

  #
  isP10: Boolean!

  #
  isFollowing: Boolean!

  #
  avatar: String!
}

#
type RankingConnection {
  #
  pageInfo: PageInfo!

  #
  list: [Ranking!]!
}

#
type RankingResponse {
  #
  result: RankingResponse_Result!

  #
  data: RankingConnection
}

#
enum RankingResponse_Result {
  #
  SUCCESS

  #
  INVALID_ADDRESS
}

#
enum RecommFilter {
  #
  SOCIAL

  #
  NFT

  #
  DEFI

  #
  GAME
}

#
type Recommendation {
  #
  address: String!

  #
  domain: String!

  #
  ens: String!

  #
  avatar: String!

  #
  recommendationReason: String!

  #
  followerCount: Int!
}

#
type RecommendationConnection {
  #
  pageInfo: PageInfo!

  #
  list: [Recommendation!]!
}

#
type RecommendationResponse {
  #
  result: RecommendationResponse_Result!

  #
  data: RecommendationConnection
}

#
enum RecommendationResponse_Result {
  #
  SUCCESS

  #
  INDEXING

  #
  NO_RECOMMENDATION
}

#
input RegisterKeyInput {
  #
  address: String!

  #
  message: String!

  #
  signature: String!

  #
  network: String
}

#
type RegisterKeyResponse {
  #
  result: RegisterKeyResponse_Result!
}

#
enum RegisterKeyResponse_Result {
  #
  SUCCESS

  #
  FAILED
}

#
type SetAliasResponse {
  #
  result: SetAliasResponse_Result!
}

#
enum SetAliasResponse_Result {
  #
  SUCCESS

  #
  FAILED

  #
  INVALID_ADDRESS

  #
  AUTHENTICATION_FAILED

  #
  EMPTY_NAMESPACE

  #
  UNFOLLOWED
}

#
type SetProfileResponse {
  #
  result: SetProfileResponse_Result!
}

#
enum SetProfileResponse_Result {
  #
  SUCCESS

  #
  UNSUPPORTED_NETWORK

  #
  INVALID_ADDRESS

  #
  AUTHENTICATION_FAILED

  #
  PROFILE_NOT_EXIST
}

#
type Social {
  #
  twitter: String!
}

#
enum Source {
  #
  MOBILE

  #
  WEBSITE
}

#
enum Tag {
  #
  PLAZA

  #
  FEATURED

  #
  NFTMARKET
}

#
input TagsInput {
  #
  list: [Tag!]!
}

#
scalar Time

#
type UnFollowResponse {
  #
  result: UnFollowResponse_Result!
}

#
enum UnFollowResponse_Result {
  #
  SUCCESS

  #
  FAILED

  #
  INVALID_ADDRESS

  #
  AUTHENTICATION_FAILED

  #
  EMPTY_NAMESPACE

  #
  UNFOLLOWED
}

#
input UpdateConnectionInput {
  #
  fromAddr: String!

  #
  toAddr: String!

  #
  namespace: String!

  #
  signature: String!

  #
  operation: String!

  #
  signingKey: String!

  #
  alias: String

  #
  network: String
}

#
scalar Upload

#
type UserIdentity {
  #
  address: String!

  #
  domain: String!

  #
  ens: String!

  #
  social: Social!

  #
  avatar: String!

  #
  joinTime: String!

  #
  followerCount(namespace: String, network: String): Int!

  #
  followingCount(namespace: String, network: String): Int!

  #
  followings(
    namespace: String
    network: String
    first: Int
    after: String
  ): BasicInfoConnection!

  #
  followers(
    namespace: String
    network: String
    first: Int
    after: String
  ): BasicInfoConnection!

  #
  friends(
    namespace: String
    network: String
    first: Int
    after: String
  ): BasicInfoConnection!
}

#
type Web3EOYSummary {
  #
  joinTime: Int!

  #
  airdrops: [Airdrop!]

  #
  userType: String!

  #
  keyword: String!

  #
  greeting: String!

  #
  keywordUrl: String!

  #
  recommendations(address: String!): [Recommendation!]
}

#
type Web3EOYSummaryEligiblity {
  #
  eligible: Boolean!

  #
  imageUrl: String!
}
```