This is the folder that holds partials of a bigger component, the _partials subfolder which is found in several components folder hold code snippets that are going to be iterated over or used in multiple parts of one component but are only specific to that component or components in the same folder.

For example, consider this folder structure:
```
├───components
│   ├───cards
│   │   ├───challenge
│   │   │   │   Badges.tsx
│   │   │   │   Challenge.tsx
│   │   │   │   ConfirmTeamInvitation.tsx
│   │   │   │   Overview.tsx
│   │   │   │   RelatedContent.tsx
│   │   │   │
│   │   │   └───_partials
│   │   │           Button.tsx
│   │   │           FormTeam.tsx
│   │   │           InvitationButton.tsx
│   │   │           Learning.tsx
│   │   │           RelatedLearning.tsx
│   │   │           Reward.tsx
│   │   │
│   │   ├───community
│   │   │   │   index.tsx
│   │   │   │   List.tsx
│   │   │   │   Small.tsx
│   │   │   │
│   │   │   └───_partials
│   │   │           ListIcon.tsx
│   │   │           RewardBadge.tsx
```
Each partials folder holds code spinnets that are only going to be used in components in the same folder 
