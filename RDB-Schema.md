```sql
create table `user` (
    `id` uuid primary key default uuid_generate_v4 (),
    `detail_id` uuid not null,
    `username` varchar(32) not null,
    `password` varchar(128) not null
);

create table `user_detail` (
    `id` uuid primary key,
    `description` varchar(500) not null default ''
)

-- OAuth mapping
create table `ext_auth` (
    `user_id` uuid not null references `user` (`id`)
        on delete cascade,
    `ext_id` varchar(128) not null,
    primary key (`user_id`, `ext_id`)
);

create index `idx_ext_id` on `ext_auth` using hash (`ext_id` asc);

create table `user_health` (
    `user_id` uuid not null primary key,
    `content` varchar(16) not null,
    `timestamp` bigint not null
);

create table `chat_channel` (
    `id` uuid primary key default uuid_generate_v4 (),
    `type` varchar(8) not null,
    `name` varchar(32) not null,
    `owner` uuid not null,
    `password` varchar(32) not null
);

create table `chat_message` (
    `id` uuid primary key default uuid_generate_v4 (),
    `channel_id` uuid not null references `chat_channel` (`id`)
        on delete cascade,
    `author_id` uuid,
    `content` varchar(128) not null,
    `created_at` bigint not null
);

create index `idx_created_at` on `chat_message` using btree (`created_at` asc);

create table `chat_member` (
    `channel_id` uuid not null references `chat_channel` (`id`)
        on delete cascade,
    `user_id` uuid not null references `user` (`id`)
        on delete cascade,
    `role` varchar(16) not null,
    primary key (`channel_id`, `user_id`)
);

create table `chat_ban` (
    `channel_id` uuid not null references `chat_channel` (`id`)
        on delete cascade,
    `user_id` uuid not null references `user` (`id`)
        on delete cascade,
    `expired_at` bigint not null,
    primary key (`channel_id`, `user_id`)
);

create table `chat_global_mute` (
    `channel_id` uuid not null references `chat_channel` (`id`)
        on delete cascade,
    `user_id` uuid not null references `user` (`id`)
        on delete cascade,
    `expired_at` bigint not null,
    primary key (`channel_id`, `user_id`)
);
```