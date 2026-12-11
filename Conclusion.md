# Conclusion

I built a complete, playable *Missile Command*-style game using only digital logic on a DE2-115. The design combines several of the course's main topics: finite-state machines (game flow, explosion, enemy behavior, PS/2 receiver), arithmetic (circle collision with squared distances, scoring), and peripherals (VGA video and PS/2 keyboards).

The main idea I took away is that a hardware video game is a *per-pixel* design: instead of drawing into memory, every object is a small combinational test on the beam position, and the layering order of those tests forms the picture. Keeping all state changes on a single 60 Hz tick made the game easy to reason about and debug.


---