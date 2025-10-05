# Aplicaci-n-GUI-para-Gesti-n-de-Tareas-con-Atajos-de-Teclado
Proyecto desarrollado en Python utilizando la biblioteca Tkinter. Permite agregar, marcar como completadas y eliminar tareas mediante botones o atajos de teclado. El programa también ofrece una interfaz sencilla y funcional para la gestión de tareas.
import tkinter as tk
from tkinter import messagebox

# --- Funciones principales ---
def agregar_tarea(event=None):
    tarea = entrada_tarea.get().strip()
    if tarea:
        lista_tareas.insert(tk.END, tarea)
        entrada_tarea.delete(0, tk.END)
    else:
        messagebox.showwarning("Advertencia", "No puedes agregar una tarea vacía.")

def marcar_completada(event=None):
    try:
        seleccion = lista_tareas.curselection()
        if not seleccion:
            messagebox.showinfo("Info", "Selecciona una tarea para marcarla como completada.")
            return
        indice = seleccion[0]
        texto = lista_tareas.get(indice)
        if texto.startswith("✔️ "):
            messagebox.showinfo("Info", "La tarea ya está marcada como completada.")
        else:
            lista_tareas.delete(indice)
            lista_tareas.insert(indice, f"✔️ {texto}")
            lista_tareas.itemconfig(indice, {'fg': 'gray'})
    except Exception as e:
        messagebox.showerror("Error", str(e))

def eliminar_tarea(event=None):
    try:
        seleccion = lista_tareas.curselection()
        if not seleccion:
            messagebox.showinfo("Info", "Selecciona una tarea para eliminarla.")
            return
        indice = seleccion[0]
        lista_tareas.delete(indice)
    except Exception as e:
        messagebox.showerror("Error", str(e))

def cerrar_aplicacion(event=None):
    ventana.destroy()

# --- Configuración de la ventana principal ---
ventana = tk.Tk()
ventana.title("Gestión de Tareas - Universidad Estatal Amazónica")
ventana.geometry("500x400")
ventana.configure(bg="#E6F0FF")

# --- Widgets ---
titulo = tk.Label(ventana, text="Gestión de Tareas", font=("Arial", 18, "bold"), bg="#E6F0FF")
titulo.pack(pady=10)

entrada_tarea = tk.Entry(ventana, width=40, font=("Arial", 12))
entrada_tarea.pack(pady=5)

# Botones
frame_botones = tk.Frame(ventana, bg="#E6F0FF")
frame_botones.pack(pady=10)

btn_agregar = tk.Button(frame_botones, text="Agregar Tarea", command=agregar_tarea, bg="#A7C7E7")
btn_agregar.grid(row=0, column=0, padx=5)

btn_completar = tk.Button(frame_botones, text="Marcar Completada", command=marcar_completada, bg="#A7C7E7")
btn_completar.grid(row=0, column=1, padx=5)

btn_eliminar = tk.Button(frame_botones, text="Eliminar Tarea", command=eliminar_tarea, bg="#A7C7E7")
btn_eliminar.grid(row=0, column=2, padx=5)

# Lista de tareas
lista_tareas = tk.Listbox(ventana, width=60, height=12, selectbackground="#C2E0FF", font=("Arial", 11))
lista_tareas.pack(pady=10)

# --- Atajos de teclado ---
ventana.bind('<Return>', agregar_tarea)   # Enter para agregar
ventana.bind('<c>', marcar_completada)    # C para marcar completada
ventana.bind('<d>', eliminar_tarea)       # D para eliminar
ventana.bind('<Delete>', eliminar_tarea)  # Delete también elimina
ventana.bind('<Escape>', cerrar_aplicacion)  # Esc para cerrar

# --- Mensaje inferior ---
info = tk.Label(
    ventana,
    text="Atajos: [Enter] Añadir | [C] Completar | [D/Delete] Eliminar | [Esc] Salir",
    bg="#E6F0FF", fg="gray", font=("Arial", 10)
)
info.pack(pady=10)

# --- Iniciar la app ---
ventana.mainloop()
