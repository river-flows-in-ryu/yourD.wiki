persist 미들웨어를 사용하면 zustand 상태를 저장소 (local,AsyncStorage,IndexDB)등에 저장하여 유지가 가능하다고한다.

```
export const useUserIdStore = create(
  persist<IsUserId>(
    (set) => ({
      userId: 0,
      setUserId: (num: number) => set((state) => ({ userId: num })),
    }),
    {
      name: "userId",
      storage: createJSONStorage(() => localStorage),
    }
  )
);
```

이를 이용하여 userId를 전역적으로 관리할수있게 저장하였다.