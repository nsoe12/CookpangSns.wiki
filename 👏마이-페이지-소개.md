# ✔️나의 역할
>back-end : 내 정보 수정, 마이 페이지(장바구니,게시물,내 팔로우,팔로잉), 유페이지(게시물,팔로우,팔로잉)<br/>
>front-end : 결제창,장바구니 모듈

## 📌 기능 소개
* 내 게시물 리스트 보기
* 내 장바구니 리스트 보기
* 내 결제 목록 보기
* 나의 팔로워, 팔로잉 모듈
* 총 게시물 갯수 카운트

<details>
<summary>💬Code_장바구니Controller</summary>
<div markdown="">

```java
package com.cookpang.app.user.mypage;

public class PaymentListOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		
		req.getParameter("userNumber");
		HttpSession session = req.getSession();
		Integer userNumber = (Integer)session.getAttribute("userNumber");
		PaymentDAO paymentDAO = new PaymentDAO();
		int total = paymentDAO.getTotalList(userNumber);
	
	
		List <PaymentVO> payments= paymentDAO.paymentList(pageMap);

		paymentResult.add("userPaymentList", paymentList);
		
		paymentResult.addProperty("startPage", startPage);
		paymentResult.addProperty("endPage", endPage);
		paymentResult.addProperty("page", page);
		paymentResult.addProperty("realEndPage", realEndPage);

		System.out.println("*******************");
		System.out.println(paymentResult);
		resp.setContentType("application/json; charSet=utf-8");

	
		PrintWriter out = resp.getWriter();
		out.print(paymentResult.toString());
		System.out.println(paymentResult.toString());
		out.close();

//		req.getRequestDispatcher("/app/mypage.jsp").forward(req, resp);
	}

}

```
</div>
</details>
