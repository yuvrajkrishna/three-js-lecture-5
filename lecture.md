

# move the render.render(...) in it and increase the cube rotation

const tick = () =>{
    mesh.rotation.y += 0.01
    renderer.render(scene,camera)
    window.requestAnimationFrame(tick)
}

tick()

# Unfortunately , the higher the framerate , the faster the rotation


# Adaption to framerate

# we need to know how much time it's been since the last tick 

# Use Date.now() to get the current timestamp
const time = Date.now()


# add gsap to the dependencis with npm install --save gsap@3.5.1

# import it with import gsap from 'gsap'


# create a tween with gsap.to(....)