# Social Network

The social layer turns TripVYBR from a planning tool into a travel community.

## Core Concepts

### Follow System
- **One-way follows** (like Instagram/Strava, not mutual friendships)
- Follow requests for private accounts; auto-accept for public accounts
- Follower/following counts on profile
- "Friends" = mutual follows (both follow each other)

### Activity Feed
- Chronological feed of actions from people you follow
- Action types: published a trip, booked an activity, wrote a moment, cloned a trip
- Tap any feed item to view the trip

### Comments
- Trip-level comments (not per-activity — keeps it simple)
- Threaded replies (one level deep)
- Comment author avatar + timestamp

### Likes / Reactions
- Simple heart/like on published trips
- Like count visible on trip cards

## Data Model

### New Tables

**`user_follows`**
| Column | Type | Notes |
|--------|------|-------|
| follower_id | uuid (FK → auth.users) | PK with following_id |
| following_id | uuid (FK → auth.users) | |
| status | text | 'pending' or 'accepted' |
| created_at | timestamptz | |

**`trip_comments`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| user_id | uuid (FK → auth.users) | |
| parent_id | uuid (FK → trip_comments) | Nullable, for replies |
| body | text | |
| created_at | timestamptz | |

**`trip_likes`**
| Column | Type | Notes |
|--------|------|-------|
| trip_id | uuid (FK → trips) | PK with user_id |
| user_id | uuid (FK → auth.users) | |
| created_at | timestamptz | |

**`activity_feed`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| actor_id | uuid (FK → auth.users) | Who did the action |
| action_type | text | 'published', 'booked', 'moment', 'cloned', 'commented' |
| trip_id | uuid (FK → trips) | |
| metadata | jsonb | Extra context (comment text, activity name, etc.) |
| created_at | timestamptz | |

### Profile Extensions
Add to `user_profiles`:
- `bio` text
- `is_public` boolean (default true)

### Trip Privacy Extensions
Add to `trips`:
- `visibility` text ('public' | 'friends' | 'private'), default 'private'
- `is_published` boolean, default false

## Feed Algorithm

Simple chronological for v1:
```sql
SELECT af.*, up.display_name, up.avatar_type, up.avatar_value
FROM activity_feed af
JOIN user_profiles up ON up.id = af.actor_id
WHERE af.actor_id IN (
  SELECT following_id FROM user_follows
  WHERE follower_id = :current_user AND status = 'accepted'
)
ORDER BY af.created_at DESC
LIMIT 50
```

Feed items are inserted on each action (denormalized for fast reads).

## Privacy Model

| Visibility | Who can see | Searchable |
|-----------|-------------|------------|
| public | Everyone | Yes |
| friends | Mutual follows only | No |
| private | Trip members only | No |

## New Pages

| Route | Page | Purpose |
|-------|------|---------|
| `/explore` | ExplorePage | Browse/search public trips |
| `/feed` | FeedPage | Activity feed from people you follow |
| `/profile/:userId` | ProfilePage | Public profile + trip gallery |
| `/followers` | FollowersPage | Manage followers/following |

## RLS Policies

- `user_follows`: Users can read their own follows + follows targeting them. Insert/delete own follows only.
- `trip_comments`: Public read on published trips. Auth insert.
- `trip_likes`: Public read on published trips. Auth insert/delete own.
- `activity_feed`: Read where actor_id is in your following list.
