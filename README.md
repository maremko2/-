# -from customtkinter import *
from random import *

def show_psw(value):
    global diff_passowrd
    diff_password = int(value)
    count_psw_chars_label.configure(text = f'{int(value)}')
    generate_psw()

def generate_psw():
    global diff_passowrd
    chars = [char for char in 'qwertyuiopasdfghjklzxcbnm']
    spec_char = [char for char in '!@#$%^&*()_+']
    avaliable_value = []
    result = ''
    if l_chars_btn.get():
        avaliable_value += chars
    if up_chars_btn.get():
        avaliable_value += [char.upper() for char in chars]
    if spec_chars_btn.get():
        avaliable_value += spec_char
    if number_chars_btn.get():
        avaliable_value += [str(i) for i in range (0, 10)]

    for i in range(diff_passowrd):
        result += choice(avaliable_value)

    password_entry.delete(0, 'end')
    password_entry.insert(0, result)

diff_passowrd = 1000
wind = CTk()
wind.geometry("1000x1000")
wind.maxsize(1000, 1000)
wind.title('Generator')

set_appearance_mode('dark')
set_default_color_theme('blue')

password_entry = CTkEntry(wind, width = 220)
password_entry.grid(row=0, column=1, padx=10, pady=10)

btn_generate = CTkButton(wind, text='Generate', command=generate_psw)
btn_generate.grid(row=0, column=2, padx=30)

setting_frame_l = CTkFrame(wind, width =200)
setting_frame_l.grid(row=1, column=0)

l_chars_btn = CTkCheckBox(setting_frame_l, text='малі літери', width=220)
l_chars_btn.pack(pady=5)

up_chars_btn = CTkCheckBox(setting_frame_l, text='великі літери', width=220)
up_chars_btn.pack(pady =5)

spec_chars_btn = CTkCheckBox(setting_frame_l, text='спеціальні символи', width=220) 
spec_chars_btn.pack(pady =5)

number_chars_btn = CTkCheckBox(setting_frame_l, text='цифри', width=220)
number_chars_btn.pack(pady =5)

setting_frame_r = CTkFrame(wind)
setting_frame_r.grid(row=1, column=1)

count_password_chars_slider = CTkSlider(setting_frame_r, from_=1, to=64, orientation='vertical', command=show_psw)
count_password_chars_slider.pack(side='right')

count_psw_chars_label = CTkLabel(setting_frame_r, text ='5', width=80)
count_psw_chars_label.pack(side='left', padx=20)

wind.mainloop()
