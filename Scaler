import tkinter as tk
from tkinter import *

#temperature scaler

def submit():
   # print('The temperature is: '+ str(scale.get()) + 'Degrees C')
    result.config(text='The temperature is: '+ str(scale.get()) + ' Degrees C')
    result.pack(pady=10)

win=tk.Tk()
win.title('Scaler')

icon= tk.Label(win,text='🔥',font=('Arial',35))
icon.pack(pady=5)

scale= Scale(win,from_=100,to=0,length=500,font=('Consolas',15),tickinterval=10, resolution=5,
             troughcolor="#ebd691",fg="#d84f4f")
scale.pack()
scale.set(30)

icon= tk.Label(win,text='🧊',font=('Arial',35))
icon.pack(pady=5)

btn= Button(win,text='Submit',command=submit,bg="#ffa75f",font=('Arial',11,'bold'))
btn.pack(pady=10)

result=tk.Label(win,text='',font=('Arial',11),wraplength=80,fg='#333333')

win.mainloop()
