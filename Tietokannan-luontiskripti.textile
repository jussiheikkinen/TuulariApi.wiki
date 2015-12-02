SET QUOTED_IDENTIFIER OFF;
GO
IF SCHEMA_ID(N'dbo') IS NULL EXECUTE(N'CREATE SCHEMA [dbo]');
GO

-- --------------------------------------------------
-- Dropping existing FOREIGN KEY constraints
-- --------------------------------------------------

IF OBJECT_ID(N'[dbo].[FK_Announcement_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Announcement] DROP CONSTRAINT [FK_Announcement_User];
GO
IF OBJECT_ID(N'[dbo].[FK_Attendance_Announcement]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Attendance] DROP CONSTRAINT [FK_Attendance_Announcement];
GO
IF OBJECT_ID(N'[dbo].[FK_Attendance_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Attendance] DROP CONSTRAINT [FK_Attendance_User];
GO
IF OBJECT_ID(N'[dbo].[FK_Comment_Announcement]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Comment] DROP CONSTRAINT [FK_Comment_Announcement];
GO
IF OBJECT_ID(N'[dbo].[FK_Comment_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Comment] DROP CONSTRAINT [FK_Comment_User];
GO
IF OBJECT_ID(N'[dbo].[FK_Event_Announcement]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Event] DROP CONSTRAINT [FK_Event_Announcement];
GO
IF OBJECT_ID(N'[dbo].[FK_Event_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Event] DROP CONSTRAINT [FK_Event_User];
GO
IF OBJECT_ID(N'[dbo].[FK_Location_Event]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[Location] DROP CONSTRAINT [FK_Location_Event];
GO
IF OBJECT_ID(N'[dbo].[FK_UserData_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[UserData] DROP CONSTRAINT [FK_UserData_User];
GO
IF OBJECT_ID(N'[dbo].[FK_PK_AuthToken_User]', 'F') IS NOT NULL
    ALTER TABLE [dbo].[AuthToken] DROP CONSTRAINT [FK_PK_AuthToken_User];
GO

-- --------------------------------------------------
-- Dropping existing tables
-- --------------------------------------------------

IF OBJECT_ID(N'[dbo].[Announcement]', 'U') IS NOT NULL
    DROP TABLE [dbo].[Announcement];
GO
IF OBJECT_ID(N'[dbo].[Attendance]', 'U') IS NOT NULL
    DROP TABLE [dbo].[Attendance];
GO
IF OBJECT_ID(N'[dbo].[AuthToken]', 'U') IS NOT NULL
    DROP TABLE [dbo].[AuthToken];
GO
IF OBJECT_ID(N'[dbo].[Comment]', 'U') IS NOT NULL
    DROP TABLE [dbo].[Comment];
GO
IF OBJECT_ID(N'[dbo].[Event]', 'U') IS NOT NULL
    DROP TABLE [dbo].[Event];
GO
IF OBJECT_ID(N'[dbo].[Location]', 'U') IS NOT NULL
    DROP TABLE [dbo].[Location];
GO
IF OBJECT_ID(N'[dbo].[User]', 'U') IS NOT NULL
    DROP TABLE [dbo].[User];
GO
IF OBJECT_ID(N'[dbo].[UserData]', 'U') IS NOT NULL
    DROP TABLE [dbo].[UserData];
GO

-- --------------------------------------------------
-- Creating all tables
-- --------------------------------------------------

-- Creating table 'Announcements'
CREATE TABLE [dbo].[Announcements] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [TimeStart] datetime  NOT NULL,
    [TimeEnd] datetime  NOT NULL,
    [Expiration] datetime  NOT NULL,
    [Summary] nvarchar(512)  NOT NULL,
    [Location] nvarchar(256)  NOT NULL,
    [Latitude] float  NULL,
    [Longitude] float  NULL,
    [Activity] float  NULL,
    [Level] tinyint  NULL,
    [Title] nvarchar(32)  NOT NULL
);
GO

-- Creating table 'Attendances'
CREATE TABLE [dbo].[Attendances] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [AnnouncementId] int  NOT NULL,
    [CreateTime] datetime  NOT NULL
);
GO

-- Creating table 'AuthTokens'
CREATE TABLE [dbo].[AuthTokens] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [GenerationTime] datetime  NOT NULL,
    [Token] nvarchar(56)  NOT NULL
);
GO

-- Creating table 'Comments'
CREATE TABLE [dbo].[Comments] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [AnnouncementId] int  NOT NULL,
    [CreateTime] datetime  NOT NULL,
    [Comment1] nvarchar(256)  NOT NULL
);
GO

-- Creating table 'Events'
CREATE TABLE [dbo].[Events] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [AnnouncementId] int  NOT NULL,
    [StartTime] datetime  NULL,
    [EndTime] datetime  NULL
);
GO

-- Creating table 'Locations'
CREATE TABLE [dbo].[Locations] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [CreateTime] datetime  NOT NULL,
    [Latitude] float  NOT NULL,
    [Longitude] float  NOT NULL,
    [EventId] int  NOT NULL
);
GO

-- Creating table 'Users'
CREATE TABLE [dbo].[Users] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [Email] nvarchar(128)  NOT NULL,
    [Password] nvarchar(64)  NULL,
    [Nickname] nvarchar(64)  NULL
);
GO

-- Creating table 'UserDatas'
CREATE TABLE [dbo].[UserDatas] (
    [Id] int IDENTITY(1,1) NOT NULL,
    [UserId] int  NOT NULL,
    [Gender] int  NULL,
    [Dob] datetime  NULL,
    [Visibility] int  NOT NULL,
    [Theme] int  NOT NULL,
    [Sync] bit  NOT NULL,
    [SyncFrequency] tinyint  NULL,
    [Interests] nvarchar(256)  NULL,
    [MarkerHue] int  NULL
);
GO

-- --------------------------------------------------
-- Creating all PRIMARY KEY constraints
-- --------------------------------------------------

-- Creating primary key on [Id] in table 'Announcements'
ALTER TABLE [dbo].[Announcements]
ADD CONSTRAINT [PK_Announcements]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'Attendances'
ALTER TABLE [dbo].[Attendances]
ADD CONSTRAINT [PK_Attendances]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'AuthTokens'
ALTER TABLE [dbo].[AuthTokens]
ADD CONSTRAINT [PK_AuthTokens]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'Comments'
ALTER TABLE [dbo].[Comments]
ADD CONSTRAINT [PK_Comments]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'Events'
ALTER TABLE [dbo].[Events]
ADD CONSTRAINT [PK_Events]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'Locations'
ALTER TABLE [dbo].[Locations]
ADD CONSTRAINT [PK_Locations]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'Users'
ALTER TABLE [dbo].[Users]
ADD CONSTRAINT [PK_Users]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- Creating primary key on [Id] in table 'UserDatas'
ALTER TABLE [dbo].[UserDatas]
ADD CONSTRAINT [PK_UserDatas]
    PRIMARY KEY CLUSTERED ([Id] ASC);
GO

-- --------------------------------------------------
-- Creating all FOREIGN KEY constraints
-- --------------------------------------------------

-- Creating foreign key on [UserId] in table 'Announcements'
ALTER TABLE [dbo].[Announcements]
ADD CONSTRAINT [FK_Announcement_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE CASCADE ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Announcement_User'
CREATE INDEX [IX_FK_Announcement_User]
ON [dbo].[Announcements]
    ([UserId]);
GO

-- Creating foreign key on [UserId] in table 'Attendances'
ALTER TABLE [dbo].[Attendances]
ADD CONSTRAINT [FK_Attendance_Announcement]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Announcements]
        ([Id])
    ON DELETE NO ACTION ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Attendance_Announcement'
CREATE INDEX [IX_FK_Attendance_Announcement]
ON [dbo].[Attendances]
    ([UserId]);
GO

-- Creating foreign key on [UserId] in table 'Comments'
ALTER TABLE [dbo].[Comments]
ADD CONSTRAINT [FK_Comment_Announcement]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Announcements]
        ([Id])
    ON DELETE NO ACTION ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Comment_Announcement'
CREATE INDEX [IX_FK_Comment_Announcement]
ON [dbo].[Comments]
    ([UserId]);
GO

-- Creating foreign key on [AnnouncementId] in table 'Events'
ALTER TABLE [dbo].[Events]
ADD CONSTRAINT [FK_Event_Announcement]
    FOREIGN KEY ([AnnouncementId])
    REFERENCES [dbo].[Announcements]
        ([Id])
    ON DELETE NO ACTION ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Event_Announcement'
CREATE INDEX [IX_FK_Event_Announcement]
ON [dbo].[Events]
    ([AnnouncementId]);
GO

-- Creating foreign key on [UserId] in table 'Attendances'
ALTER TABLE [dbo].[Attendances]
ADD CONSTRAINT [FK_Attendance_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE CASCADE ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Attendance_User'
CREATE INDEX [IX_FK_Attendance_User]
ON [dbo].[Attendances]
    ([UserId]);
GO

-- Creating foreign key on [UserId] in table 'AuthTokens'
ALTER TABLE [dbo].[AuthTokens]
ADD CONSTRAINT [FK_PK_AuthToken_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE CASCADE ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_PK_AuthToken_User'
CREATE INDEX [IX_FK_PK_AuthToken_User]
ON [dbo].[AuthTokens]
    ([UserId]);
GO

-- Creating foreign key on [UserId] in table 'Comments'
ALTER TABLE [dbo].[Comments]
ADD CONSTRAINT [FK_Comment_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE NO ACTION ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Comment_User'
CREATE INDEX [IX_FK_Comment_User]
ON [dbo].[Comments]
    ([UserId]);
GO

-- Creating foreign key on [UserId] in table 'Events'
ALTER TABLE [dbo].[Events]
ADD CONSTRAINT [FK_Event_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE NO ACTION ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Event_User'
CREATE INDEX [IX_FK_Event_User]
ON [dbo].[Events]
    ([UserId]);
GO

-- Creating foreign key on [EventId] in table 'Locations'
ALTER TABLE [dbo].[Locations]
ADD CONSTRAINT [FK_Location_Event]
    FOREIGN KEY ([EventId])
    REFERENCES [dbo].[Events]
        ([Id])
    ON DELETE CASCADE ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_Location_Event'
CREATE INDEX [IX_FK_Location_Event]
ON [dbo].[Locations]
    ([EventId]);
GO

-- Creating foreign key on [UserId] in table 'UserDatas'
ALTER TABLE [dbo].[UserDatas]
ADD CONSTRAINT [FK_UserData_User]
    FOREIGN KEY ([UserId])
    REFERENCES [dbo].[Users]
        ([Id])
    ON DELETE CASCADE ON UPDATE NO ACTION;
GO

-- Creating non-clustered index for FOREIGN KEY 'FK_UserData_User'
CREATE INDEX [IX_FK_UserData_User]
ON [dbo].[UserDatas]
    ([UserId]);
GO

-- --------------------------------------------------
-- Script has ended
-- --------------------------------------------------
