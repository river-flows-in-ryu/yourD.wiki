장바구니의 갯수를 갱신해주는 부분이 필요하였고 zustand 확인시 아래와 같았다.

```
const useFishStore = create((set) => ({
  fishies: {},
  fetch: async (pond) => {
    const response = await fetch(pond)
    set({ fishies: await response.json() })
  },
}))
```

이를 적용한 내 코드는 아래와 같다.

```
export const useCartCountStore = create<CartState>((set) => ({
  itemCount: 0,
  setItemCount: (count) => set({ itemCount: count }),
  fetchCartItemCount: async (userId) => {
    try {
      const res = await commonFetch(
        `${process.env.NEXT_PUBLIC_API_URL}/cart/count?user_id=${userId}`,
        "get"
      );
      if (res) {
        set({ itemCount: res.totalCount });
      }
    } catch (error) {
      if (error instanceof Error) {
        alert(error.message);
      }
    }
  },
}));
```

userId를 전달받아서 유저의 장바구니 갯수를 가져오는 fetch 실행
이후 set을 이용하여 전달받은 값의 총 갯수 갱신

사용하는 부분에서는 아래와 같다.
아래의 코드는 장바구니에 있는 상품을 삭제한후에 모달을 닫고 갯수를 가져오는 코드이다.<br/>
장바구니의 수정 , 삭제 , 추가 시에 호출하여 사용
```
  async function handleClickDelete() {
    try {
      const res = await commonFetch(
        `${process.env.NEXT_PUBLIC_API_URL}/cart`,
        "DELETE",
        payload
      );
      if (res.message === "SUCCESS") {
        //
        await fetchCartItemCount(userId);
        //
      }
    } catch (error) {
      if (error instanceof Error) {
        alert(error?.message);
      }
    }
  }
```