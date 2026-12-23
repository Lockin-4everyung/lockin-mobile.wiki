# Survey aggregate data

Aggregate only; no respondent-level rows or contacts.

~~~json
{
  "source": {
    "id": "S-01",
    "type": "Google Forms self-report",
    "sheet": "Câu trả lời biểu mẫu 1",
    "read_range": "All 19 response rows (Q24 contact column excluded)",
    "collection_dates": "2026-10-08/2026-11-10",
    "checked_on": "2026-12-23",
    "n": 19,
    "previous_snapshot": {
      "checked_on": "2026-10-19",
      "collection_dates": "2026-10-08/2026-10-12",
      "n": 12
    },
    "recruitment": "HCMUT-internal survey; recruitment channel and individual affiliation not verified",
    "privacy": "Aggregate only. No contact details, exact timestamps or respondent-level rows."
  },
  "counts": {
    "screening_student": {
      "Có": 19
    },
    "screening_recent_self_study": {
      "Có": 19
    },
    "Q1_year": {
      "Năm 4": 13,
      "Năm 3": 5,
      "Năm 2": 1
    },
    "Q2_days": {
      "3-4 ngày": 11,
      "1-2 ngày": 6,
      "5-7 ngày": 2
    },
    "Q3_recent_session": {
      "Tôi bắt đầu nhưng trễ hơn dự định": 11,
      "Tôi bắt đầu gần đúng thời gian dự định và hoàn thành phần lớn kế hoạch": 3,
      "Tôi bắt đầu nhưng bỏ giữa chừng": 2,
      "Tôi trì hoãn và cuối cùng không học": 2,
      "Tôi không nhớ rõ": 1
    },
    "Q4_reasons": {
      "phone_entertainment": 10,
      "tired": 10,
      "hard_to_start": 6,
      "no_close_deadline": 5,
      "no_urgency_to_start": 4,
      "dont_know_where_to_start": 3,
      "alone_easy_to_quit": 2,
      "interrupted": 2,
      "rarely_happens": 2
    },
    "Q5_methods": {
      "alone": 12,
      "todo": 7,
      "library_cafe": 6,
      "friends": 4,
      "blocker": 3,
      "pomodoro": 2,
      "calls": 2,
      "discord_room": 2,
      "other": 2
    },
    "Q6_friend_appointments": {
      "Có, vài lần": 7,
      "Chưa từng": 6,
      "Có, khá thường xuyên": 3,
      "Có, nhưng rất hiếm": 3
    },
    "Q7_last_group_session": {
      "Có người vào trễ": 9,
      "Có người bỏ giữa chừng": 1,
      "Có người đã đồng ý nhưng không xuất hiện": 1,
      "Cuối cùng cả nhóm không học": 1,
      "Khác": 1,
      "(Không trả lời - branching)": 6
    },
    "Q8_accountability": {
      "Có trách nhiệm hơn một chút": 7,
      "Có trách nhiệm xuất hiện hoặc tiếp tục học hơn rõ rệt": 6,
      "(Không trả lời - branching)": 6
    },
    "Q7B_no_appointment_multiselect": {
      "Tôi thích học một mình hơn": 6,
      "Khó tìm thời gian trùng nhau": 2,
      "Việc rủ hoặc hẹn khá phiền": 2,
      "Học cùng dễ thành nói chuyện hoặc mất tập trung": 1
    },
    "Q10_commitment_rating": {
      "1": 3,
      "2": 2,
      "3": 5,
      "4": 6,
      "5": 3
    },
    "Q11_value": {
      "Có giờ bắt đầu và kết thúc rõ ràng": 4,
      "Biết chính xác ai đã đồng ý tham gia": 4,
      "Đến giờ thấy ai đã điểm danh": 3,
      "Biết ai không xuất hiện hoặc bỏ sớm": 2,
      "Thấy lịch sử mình đã giữ hoặc bỏ bao nhiêu cam kết": 2,
      "Có lời nhắc trước giờ bắt đầu": 2,
      "Không phần nào đặc biệt có giá trị": 2
    },
    "Q12_different_rooms": {
      "Không; nếu không cùng phòng thì cam kết gần như vô nghĩa": 7,
      "Có, gần như không khác việc cùng một phòng": 4,
      "Có, nhưng yếu hơn một chút": 4,
      "Yếu hơn nhiều; tôi cần ở cùng một phòng mới cảm thấy có trách nhiệm": 3,
      "Tùy người hoặc tình huống": 1
    },
    "Q13_concerns": {
      "matching_times": 7,
      "messaging_enough": 6,
      "too_many_steps": 5,
      "peer_pressure": 5,
      "spontaneous_study": 4,
      "same_as_timer": 3,
      "visibility": 2,
      "friends_wont_install": 2,
      "other": 1
    },
    "Q15_public_room_rating": {
      "1": 6,
      "2": 3,
      "3": 2,
      "4": 6,
      "5": 2
    },
    "Q18_notifications": {
      "own_reminder": 11,
      "invite": 11,
      "friend_matching_time": 5,
      "only_joined_commitments": 5,
      "public_matching_time": 3,
      "public_popular_starting": 2,
      "none": 1
    },
    "Q19_preferred_alternative": {
      "Tự đặt bộ đếm thời gian hoặc dùng Pomodoro": 5,
      "Nhắn Messenger, Zalo hoặc Discord để hẹn một người bạn": 4,
      "Đi thư viện hoặc quán cà phê": 4,
      "Tạo hoặc tham gia một cam kết trong ứng dụng với một vài người cụ thể": 3,
      "Gọi thoại hoặc gọi video với bạn bè": 2,
      "Tôi không có nhu cầu tạo thêm trách nhiệm với kế hoạch học": 1
    },
    "Q20_install_intention": {
      "Tôi không ngại cài nếu tính năng cam kết và bạn bè thật sự hữu ích": 8,
      "Tôi chỉ cài nếu một vài người bạn của tôi cũng dùng": 5,
      "Tôi muốn thử qua liên kết hoặc trang web trước, chỉ cài nếu thấy hữu ích": 3,
      "Tùy trải nghiệm hoặc thời điểm": 2,
      "Tôi có xu hướng không cài thêm ứng dụng cho nhu cầu này": 1
    },
    "Q23_followup_opt_in": {
      "Không": 12,
      "Có": 6,
      "(Không trả lời)": 1
    }
  },
  "derived": {
    "Q3_slippage_count": 15,
    "Q3_slippage_pct": 78.95,
    "Q6_friend_scheduled_count": 13,
    "Q8_increased_accountability_of_scheduled": 13,
    "Q21_planned_sessions": 85,
    "Q22_reported_mostly_completed_sessions": 61,
    "Q21_Q22_completion_pct": 71.76,
    "Q21_Q22_people_below_plan": 14,
    "Q10_sum": 61,
    "Q10_mean": 3.2105,
    "Q10_rating_4_5": 9,
    "Q15_sum": 52,
    "Q15_mean": 2.7368,
    "Q15_rating_4_5": 8,
    "Q15_rating_1_2": 9,
    "feedback_meaningful_respondents": 6,
    "note": "Multi-select totals may exceed N=19. Q7/Q8 denominator is n=13 (6 blanks are branching exclusions); Q7B denominator is n=6. Updated 2026-12-23 from 12 to 19 responses."
  }
}
~~~
